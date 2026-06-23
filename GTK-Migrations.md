# Title: `GtkEventControllerKey` silently fails on `override_redirect` windows — worked fine in GTK 3

Post:

In GTK 3, `connect_key_press_event` dispatched X11 key events to widget signal handlers regardless of window focus. We use `override_redirect` windows (transparent overlay lens), which never receive WM focus, and key events worked reliably.

In GTK 4, `GtkEventControllerKey` requires the surface to have compositor keyboard focus. Since `override_redirect` surfaces never get focus, the controller silently never fires. Same X11 server, same window type, only GTK version changed.

The official migration guide (https://docs.gtk.org/gtk4/migrating-3to4.html) maps `::key-press-event` → `GtkEventControllerKey` but doesn't mention this behavioral change or that the controller is a no-op on focusless windows.

Current workarounds we're aware of:

Polling `XQueryKeymap` — works but wastes CPU on every poll cycle
X11 passive key grabs on root window via `XGrabKey` — **implemented and working** in the main lenzu crate (see below)

Are there any GTK4-native solutions for receiving key events on override_redirect / focusless windows? Am I missing a controller, or is there a way to forward X11 events into GTK4's event system?

---



The reason you are hitting this wall is that GTK4 completely re-architected its input and event propagation model.

In GTK3, key events were heavily bound to the underlying GDK backend window (`GdkWindow`), which allowed X11 to feed raw key events into a widget even if the Window Manager considered it an unfocused `override_redirect` surface. In GTK4, `GdkWindow` is gone, replaced by **`GdkSurface`**. GTK4 surfaces are strictly tied to the concept of a top-level compositor state; if the surface does not possess logical keyboard focus, the internal `GtkEventController` engine simply short-circuits and ignores the hardware events.

There is **no native GTK4-only configuration** that will force a `GtkEventControllerKey` to fire on a focusless, `override_redirect` surface. If you want to keep Lenzu's zero-focus lens design on X11 while upgrading the core toolkit, you have to bypass the high-level GTK4 event loop for hotkeys.

Here are the standard native ways developers handle this in the modern Rust/GTK4 ecosystem:

---

## 1. The Right Way: X11 Passive Key Grabs via `XGrabKey`

Instead of polling (which wastes CPU cycles) or fighting GTK4’s event controllers, you should explicitly tell the X11 server to intercept the `Shift` key globally and forward it to your window.

Since Lenzu is a Rust app, you can hook into the low-level X11 connection underneath GTK4 using the `x11-dl` or `x11rb` crate.

### The Implementation Workflow

1. When your GTK4 application initializes and realizes it is on an X11 backend, fetch the raw X11 Display pointer and the raw Window ID from GDK4.
2. Issue an `XGrabKey` request on the root window targeting your specific modifier/key (e.g., `Shift`).
3. Instead of using a `GtkEventController`, hook into the GDK event framework using `gdk_x11_display_error_trap_push` or a custom event loop filter to catch the `KeyPress` event when X11 fires it.

---

## 2. Using `Gdk.Device` directly (Bypassing Controllers)

If you don't want to write raw X11 binding code, you can attempt to spy on the global seat devices. GTK4 event controllers require surface focus, but the underlying GDK seat tools sometimes allow you to track state if the surface is running as an explicit input overlay.

You can look at using a **Global Device Grab**:

```rust
// Warning: This can make your overlay block mouse inputs to background windows 
// if not carefully ungrabbed immediately.
if let Some(seat) = display.default_seat() {
    seat.grab(&surface, Gdk::SeatCapabilities::KEYBOARD, false, None, None, None);
}

```

However, for an `override_redirect` window that needs to remain non-interactive, a full seat grab usually breaks the ability for the user to type into the application *beneath* Lenzu, which defeats your accessibility design.

---

## 3. How to extract X11 Handles in GTK4 (Rust)

To implement the `XGrabKey` workaround, you must safely cast your modern GTK4 objects down to their underlying raw X11 primitives. This requires pulling in the `gdk4-x11` crate features:

```rust
use gtk4::prelude::*;
use gdk4_x11::prelude::*;
use gdk4_x11::{X11Display, X11Surface};

// Assuming 'window' is your main Gtk::ApplicationWindow
if let Some(surface) = window.surface() {
    // Check if we are actually running on X11 before trying to grab
    if let Some(x11_surface) = surface.downcast_ref::<X11Surface>() {
        let xproto_window_id = x11_surface.xid(); // This is your raw X11 Window ID
        
        let display = window.display();
        if let Some(x11_display) = display.downcast_ref::<X11Display>() {
            let raw_x_display_ptr = x11_display.xdisplay(); // *mut x11::xlib::Display
            
            // Now you can call raw XGrabKey using your x11-dl crate bindings
            unsafe {
                // x11::xlib::XGrabKey(raw_x_display_ptr, ... xproto_window_id ...);
            }
        }
    }
}

```

---

## Summary Verdict for Lenzu

The migration guide fails to mention this because GTK4 was intentionally designed to deprecate desktop-utility paradigms that break cross-platform rules (specifically to enforce compatibility with Wayland's strict isolation model).

Since you are aiming for a **Dual-Backend (X11 + Wayland)** design:

* **For X11:** Transition away from the broken GTK4 key controllers entirely and implement an **`XGrabKey` passive grab loop** via Rust. It will drop your CPU overhead down to absolute zero compared to your current polling strategy.
* **For Wayland:** You will be bypassing GTK keys entirely anyway by routing through the **ASHPD / XDG Desktop Portal** hotkey triggers, meaning the loss of `GtkEventControllerKey` functionality won't block your modern Linux build path.

---

### Follow-up: Implementation Status (2026-06-22)

The main `lenzu` crate has been fully migrated to GTK4 (`gtk4-rs` 0.8 / `gdk4-x11` 0.8) on branch `feat/gtk4-upgrade-test`.  All GTK3 lens idioms have been replaced.

#### XGrabKey (keyboard combos)

- **Passive grabs registered** for ESC, Shift+ESC, Shift+H, Shift+Tab on the X11 root window, with NumLock/CapsLock lock-modifier variants (4 combos × 4 lock states = 16 total `XGrabKey` calls).
- **Event polling** replaces `XQueryKeymap` — `poll_x11_events()` drains `x11rb::Event::KeyPress` from the connection buffer each 16ms tick, with no round-trip overhead.
- **Rising-edge + debounce** — 200ms debounce prevents auto-repeat double-trigger.
- **Shift detection** uses the `state` field of `KeyPressEvent` directly (`KeyButMask::SHIFT`).

#### XGrabButton (Shift+Click consumed by Lenzu)

- **Problem encountered:** With the lens window click-through (empty input region), `Shift+Button1` passed straight through to the browser, opening a new tab/window while Lenzu simultaneously triggered OCR — confusing and wrong.
- **Solution:** Add `XGrabButton` passive grabs for `Shift+Button1` and `Ctrl+Shift+Button1` on the root window, registered alongside `XGrabKey` in `setup_key_grabs()`.  Same 4 lock-modifier combinations per button, 8 total `XGrabButton` calls.
- **Event routing:** `Event::ButtonPress` events are drained in the same `poll_x11_events()` call that drains `Event::KeyPress`.  `is_shift_click` and `force_remote` are now derived from the button events, not from the `query_pointer` mask.
- **`GrabMode::ASYNC`** is critical — non-freezing: the X server does not pause event delivery for other windows while our grab is active.  The browser simply never receives `Shift+Button1`.

**Key insight validated:** By opening our own `RustConnection` (via x11rb), we bypass GDK's event system entirely for both hotkeys and the capture trigger.  The passive grabs deliver events to our connection even though the GTK4 window never receives focus.

#### Known issue: lens occasionally "stuck" visible (2026-06-22)

After OCR completes, the lens window sometimes remains visible (on-screen) until the user toggles the Shift key.  Root cause not yet identified — likely a race between the `last_capture` timer and the `shift_held` state from `query_pointer` during the post-capture display window.  The `XGrabButton` fix did not regress this (it was present before).  Workaround: toggle Shift to dismiss.

---

## Consolidated Migration Reference

The sections below consolidate GTK3→GTK4 migration documentation from across the workspace into a single reference. Source documents now link here instead of maintaining their own copies.

### Full Workaround Table (Prototypes Workspace)

The workspace members in `lenzu-prototypes` were ported from GTK3 0.18.2→GTK4 0.11.3.

| Problem | Workaround |
|---------|------------|
| `gdk::Screen::default()` removed — no root window for pointer tracking | Use `x11rb::query_pointer()` on root window directly |
| `surface.move_to()` not exposed in gtk4-rs 0.11 | Use x11rb `configure_window()` with `ConfigureWindowAux::new().x(y).y(y)` |
| `surface.input_shape_combine_region()` not exposed | Use `surface.set_input_region(Some(&region))` with empty `Region` |
| `window.set_keep_above(true)` removed | Use x11rb `_NET_WM_STATE` ClientMessage **only for WM-managed windows**; with `override_redirect=1` use `ConfigureWindowAux::stack_mode(StackMode::ABOVE)` directly |
| GTK3 `WindowType::Popup` (free `override_redirect`) has no GTK4 equivalent | Call `change_window_attributes(xid, ChangeWindowAttributesAux::new().override_redirect(1u32))` via x11rb **before** `present()`; required or WMs silently reject `configure_window(-10000,-10000)` |
| **GTK4 regression:** `EventControllerKey` only fires when window has WM focus. GTK3's `connect_key_press_event` dispatched X11 key events directly to the widget's XID without a focus gate. Same X11 server, same window, same `override_redirect` — only GTK version changed. | X11 passive key grabs (`XGrabKey`) on root window via x11rb — replaces GTK event controller entirely. Events delivered to our connection buffer; polled in 16ms timer with rising-edge + 200ms debounce. Zero round-trip overhead vs `query_keymap` polling. |
| `Shift+Button1` click-through to browser — even with click-through input region, `Shift+Button1` reaches the window under the lens (e.g. browser opens a new tab). Old GTK3 code detected `is_shift_click` from `query_pointer` mask, never preventing delivery. | X11 passive button grabs (`XGrabButton`) on root window — same pattern as `XGrabKey`. Registered for `Shift+Button1` and `Ctrl+Shift+Button1` (8 calls, 4 lock-modifier variants each). `GrabMode::ASYNC` = non-freezing. Browser never receives `Shift+Button1`. `ButtonPress` events drained in same 16ms poll loop as `KeyPress`. |
| **GTK4 lens always visible** — `configure_window(-10000,-10000)` silently rejected by WM because GTK4 `ApplicationWindow` is WM-managed (no `override_redirect`). In GTK3, `WindowType::Popup` auto-set `override_redirect=True`. | Call `change_window_attributes(xid, ChangeWindowAttributesAux::new().override_redirect(1u32))` via x11rb **after `realize()`, before `present()`**. XID not valid until `realize()` creates the surface. |
| `gdk::keys::constants` module is private | Use `gdk::Key::Escape` directly |
| `pangocairo::show_layout()` not at crate root | Use `pangocairo::functions::show_layout()` |
| `gdk_pixbuf::CairoContextExt` not at crate root | Use `gdk_pixbuf::prelude::*` and call `cr.set_source_pixbuf()` as trait method |
| `style_context().add_provider()` deprecated since GTK4 4.10 | Use `gtk4::style_context_add_provider_for_display()` (raw FFI) |
| `window.display()` ambiguous (`RootExt` vs `WidgetExt`) | Use `gtk4::prelude::RootExt::display(&window)` explicitly |
| `OnceLock::get_or_try_init()` unstable | Use manual `set()` + `get()` pattern |
| glib `clone!(@strong/@weak)` syntax removed | Use `clone!(#[strong]/#[weak])` attribute syntax in glib 0.22 |
| `X11Surface::xid()` returns `u64`, x11rb expects `u32` | Cast: `x11_surface.xid() as u32` |
| `cairo::Region::create()` returns `Region` not `Option` | Assign directly, no `if let Some` needed |
| `window.show()` deprecated | Use `window.present()` |
| `configure_window` API: x11rb 0.13 `ClientMessageEvent::new()` | Takes 4 args (format, window, atom, ClientMessageData), not 8 |
| `KeyButMask::BUTTON_1` renamed | Use `KeyButMask::BUTTON1` (no underscore) |

### Official Guide Cross-Reference

Maps each GTK3→GTK4 migration issue to the [official migration guide](https://docs.gtk.org/gtk4/migrating-3to4.html) recommendation, noting alignment or divergence.

| Problem | Official guide says | Our workaround | Alignment |
|---------|--------------------|----------------|-----------|
| `gdk::Screen::default()` removed | "Replaced by GdkDisplay" — but GdkDisplay has no root-window pointer equivalent | x11rb `query_pointer()` on root window | ✅ Guide acknowledges X11-specific APIs need Xlib fallback |
| `gdk_window_move()` / `surface.move_to()` removed | "If you need to manually control position... use Xlib APIs" | x11rb `configure_window()` | ✅ Matches official recommendation |
| `input_shape_combine_region()` renamed | "`gdk_surface_input_shape_combine_region()` renamed to `gdk_surface_set_input_region()`" | `surface.set_input_region(Some(&region))` | ✅ We use the renamed API directly |
| `set_keep_above(true)` removed | Removed as X11-specific — "use backend APIs or set EWMH properties yourself" | x11rb `_NET_WM_STATE` ClientMessage | ✅ Matches official recommendation |
| Transparent background | "Set `rgba(255,255,255,0)` via CSS" (for simple cases) | Cairo `set_source_rgba(0,0,0,0)` + `Operator::Source` | ⚠ CSS covers simple cases; Cairo path needed for custom drawing |
| `gtk_widget_set_app_paintable()` removed | "Set background color via CSS instead" | CSS + Cairo RGBA clear | ✅ Aligned |
| Event signals removed; focusless windows no longer receive key events | Full mapping table: `::key-press-event` → `GtkEventControllerKey`, etc. **Regression not mentioned:** GTK3's `connect_key_press_event` dispatched X11 events regardless of focus. GTK4's `EventControllerKey` silently drops them. | X11 passive key grabs (`XGrabKey`) | ⚠ **GTK4 regression** — no official guidance or workaround |
| `GdkWindow` → `GdkSurface` | "Renamed. Use `GdkToplevel`/`GdkPopup` interfaces." | `window.surface()` → `surface.downcast::<X11Surface>()` | ✅ Aligned |
| `gtk_main()` / `gtk_main_iteration()` removed | "Use GtkApplication or iterate GMainLoop directly" | GtkApplication pattern | ✅ Aligned |
| `GtkContainer::add()` / `remove()` removed | "Use container-specific APIs: `gtk_box_append()`, `gtk_grid_attach()`" | `gtk_box_prepend()` / `gtk_box_append()` | ✅ Matches guide |
| `gdk_pixbuf_get_from_window()` removed | "Use backend-specific APIs" | X11 `GetImage` (ZPixmap) | ✅ Matches official recommendation |
| Global/root coordinate APIs removed | "Not all backends support them — use surface-relative equivalents" | x11rb for global coordinates | ✅ Guide confirms this is the correct fallback |
| `gtk_widget_destroy()` removed | "Use `gtk_window_destroy()` for toplevels; container-specific remove for children" | `gtk_window_destroy()` | ✅ Aligned |
| `GdkVisual` / non-RGBA visuals removed | "GTK4 always uses RGBA visuals; `GdkVisual` object removed" | Not applicable — GTK4 handles this automatically | ✅ No workaround needed |
| `gdk_device_grab()` / `gdk_seat_grab()` removed | "Use `GdkPopup:autohide` or `GtkWindow:modal`" | Not applicable — we use `override_redirect` + x11rb for lens capture | ✅ Different use case |
| Coordinate APIs changed from `int` to `double` | "Update `int*` params to `double*`" | Not hit in our code | ✅ Transparent change |

### Main Crate Migration Surface Area

The main `lenzu` crate's GTK usage is confined to a single file (`lenzu/src/main.rs`, ~180 of 1536 lines). If migrating to GTK4:

| Current (gtk-rs 0.18 GTK3) | Notes for GTK4 |
|---|---|
| `Window::new(Toplevel)` | `ApplicationWindow` or `Window` + `Application` pattern |
| `Screen::rgba_visual()`, `set_visual()` | `gtk4::WidgetExt` handles transparency differently |
| `connect_key_press_event` → `Propagation` | `EventControllerKey` → **silently fails on focusless windows**; use X11 passive key grabs instead (see above) |
| `connect_draw` → `cairo::Context` | `WidgetExt::snapshot()` with `gtk::Snapshot` (no raw Cairo) |
| `input_shape_combine_region()` | GTK4 `WidgetExt::set_size_request()` + compositor-only |
| `gdk::Display::default_seat()` | Different seat/pointer API |
| `cairo::Region::create()` | Changed to `cairo::Region::new()` (minor) |
| `pangocairo::show_layout()` | Still works in 0.22 (unchanged) |
| `gtk::events_pending()` / `main_iteration()` | Replaced by async/event-loop patterns |

### Key Combo + Button Capture Architecture (Invariants 5 + 2)

**Constraint:** ESC, Shift+ESC, Shift+H, Shift+Tab must be detectable without the lens window having keyboard focus, AND `Shift+Button1` / `Ctrl+Shift+Button1` must be consumed by Lenzu — not forwarded to the browser.

**Why GTK event controllers cannot satisfy this:**
- `override_redirect` windows never receive WM focus
- The lens is click-through, so the user cannot click to focus it
- GTK3's `connect_key_press_event` dispatched X11 key events to the widget's XID regardless of focus (via `gtk_main_do_event()`)
- GTK4's `GtkEventControllerKey` requires compositor focus — silently drops all events on focusless windows
- This is a **GTK4 regression**, not an X11 limitation: same X11 server, same window, same `override_redirect` — only GTK version changed

**Solution pipeline (both GTK3 and GTK4):**

| Phase | Approach | Status |
|-------|----------|--------|
| GTK3 original | `connect_key_press_event` on `Window` — worked because GTK3 had no focus gate | ✅ Works |
| Initial GTK4 workaround | `XQueryKeymap` polling via x11rb in 16ms timer — works but burns CPU on every poll cycle | ✅ Works, replaced |
| Final key combos | X11 passive key grabs (`XGrabKey`) on root window — event-driven, zero idle CPU | ✅ Implemented |
| Final button capture | X11 passive button grabs (`XGrabButton`) on root window — `Shift+Button1` consumed, browser never sees it | ✅ Implemented |

Standard Linux/evdev X11 keycodes used (stable across keyboard layouts): ESC=`9`, H=`43`, TAB=`23`.

**Grab registration (both key and button, all lock variants):**

```rust
let lock_bits: [u16; 4] = [0, u16::from(ModMask::LOCK), u16::from(ModMask::M2),
    u16::from(ModMask::LOCK) | u16::from(ModMask::M2)];
let shift_bits = u16::from(ModMask::SHIFT);
let ctrl_bits  = u16::from(ModMask::CONTROL);

for &lock in &lock_bits {
    // Keys
    conn.grab_key(false, root, ModMask::from(lock),              KEYCODE_ESC, ASYNC, ASYNC);
    conn.grab_key(false, root, ModMask::from(shift_bits | lock), KEYCODE_ESC, ASYNC, ASYNC);
    conn.grab_key(false, root, ModMask::from(shift_bits | lock), KEYCODE_H,   ASYNC, ASYNC);
    conn.grab_key(false, root, ModMask::from(shift_bits | lock), KEYCODE_TAB, ASYNC, ASYNC);
    // Buttons — Shift+Button1 consumed (not forwarded to browser)
    conn.grab_button(false, root, BUTTON_PRESS|BUTTON_RELEASE, ASYNC, ASYNC, NONE, NONE,
        ButtonIndex::M1, ModMask::from(shift_bits | lock));
    // Ctrl+Shift+Button1 — force-remote OCR path
    conn.grab_button(false, root, BUTTON_PRESS|BUTTON_RELEASE, ASYNC, ASYNC, NONE, NONE,
        ButtonIndex::M1, ModMask::from(ctrl_bits | shift_bits | lock));
}
conn.flush();
```

**Event polling (single drain loop handles keys and buttons):**

```rust
fn poll_x11_events() -> (Vec<(u8, u16)>, Vec<(u8, u16)>) {
    // Returns (key_events, btn_events)
    // key: (keycode, state)   btn: (button_number, state)
    loop {
        match conn.poll_for_event() {
            Ok(Some(Event::KeyPress(ke)))    => key_events.push((ke.detail, ke.state.bits())),
            Ok(Some(Event::ButtonPress(be))) => btn_events.push((be.detail, be.state.bits())),
            Ok(None) => break,
            _ => break,
        }
    }
}
```

`is_shift_click = btn_events.iter().any(|(btn, state)| btn == 1 && (state & SHIFT) != 0)`  
`force_remote   = btn_events.iter().any(|(btn, state)| btn == 1 && (state & SHIFT) != 0 && (state & CTRL) != 0)`

**Why not `query_pointer` mask for `is_shift_click`?** The mask reflects physical button state — it is `true` for the entire duration the button is held (every 16ms tick), not just on the press edge.  Using it as the OCR trigger would fire repeatedly.  The `ButtonPress` event fires exactly once per click.

### Summary: GTK3 vs GTK4 Mechanism per Invariant

| Invariant | GTK3 mechanism | GTK4 mechanism |
|-----------|---------------|----------------|
| WM bypass (override_redirect) | `WindowType::Popup` auto-sets it | `change_window_attributes(xid, override_redirect=1)` via x11rb, **after `realize()`, before `present()`** |
| Click-through (base state) | `input_shape_combine_region(None)` | `surface.set_input_region(Some(&empty_region))` |
| Shift+Button1 consumed by Lenzu | N/A in GTK3 (OCR worked despite browser also seeing click) | `XGrabButton` passive grab on root window — browser never sees `Shift+Button1` |
| Never unmap (hide off-screen) | `move_window(-10000,-10000)` + `conn.flush()` | Same |
| Pointer state (shift/position) | `query_pointer` polled in 16ms timer | Same — `query_pointer` still used for shift-held detection and cursor position |
| Shift+Click trigger | `is_shift_click` from `query_pointer` mask (BUTTON1 bit) | `ButtonPress` event from `XGrabButton` passive grab — event-driven, fires once per click |
| Key combos (ESC/H/Tab) | GDK root event filter or `query_keymap` | X11 passive key grabs (`XGrabKey`), polled from x11rb connection |
| Init order | Set hints → `show()` | `realize()` → `set_window_state()` → `input_shape_clickthrough()` → `present()` |

### Architectural Decisions

| Date | Decision | Rationale |
|------|----------|-----------|
| Pre-2026-04 | GTK4 evaluated and rejected | Graphene/gobject dep complexity, API churn, prototype build failures |
| 2026-04 | GTK3 (`gtk-rs` 0.18) — permanent choice | GTK4 abandoned; GTK3 provides everything needed and is simpler to build against |
| 2026-06-20 | GTK3 lens prototypes kept on 0.18.x | GdkScreen removal blocks GTK4 migration; GTK3 works for current needs |
| 2026-06-21 | GTK3→GTK4 migration completed (prototypes) | All 4 GTK members ported to gtk4-rs 0.11.x / glib 0.22.x; x11rb replaces removed GDK APIs |
| 2026-06-21 | GdkScreen workaround finalized | x11rb `query_pointer()` + `_NET_WM_STATE` + `configure_window()` — stable, X11-only, no GDK dependency |
| 2026-06-21 | PID scanning for XID abandoned | Unreliable due to WM reparenting, unmapped windows, timing; use `gdk4_x11::X11Surface::xid()` after `present()` |
| 2026-06-21 | Transparent draw fix | `rgba(0,0,0,0)` + `Operator::Source` clears lens; switch back to `Over` for overlays |
| 2026-06-21 | SCIM stderr noise identified | Cosmetic only; GTK4 GDK X11 auto-forks `scim-launcher -f x11`; suppress via `2>/dev/null` |
| 2026-06-21 | Workspace dual-glib fix | Pinned `gdk-pixbuf` to 0.18 in GTK3 members; added `cargo test --workspace` CI |
| 2026-06-22 | query_keymap replaced with X11 passive key grabs | XGrabKey delivers events with zero round-trip overhead; 16 grabs registered (4 combos × 4 lock states) |
| 2026-06-22 | Main lenzu crate migrated from GTK3 to GTK4 | `feat/gtk4-upgrade-test` branch; `override_redirect` + `XGrabKey` + `XGrabButton` pattern established; see §Before/After Patches below |
| 2026-06-22 | Shift+Button1 consumed via XGrabButton passive grab | Browser was receiving Shift+Click (opened new tab); XGrabButton on root window prevents delivery entirely; `is_shift_click` now event-driven (ButtonPress), not mask-based (query_pointer) |
| 2026-06-22 | query_pointer mask no longer used for is_shift_click | Mask fires every 16ms while button held — caused multi-trigger. ButtonPress event fires exactly once per click. |

### Workspace Dependency Graph (Post-Migration)

```
lenzu-prototypes workspace (all GTK4)
├── GTK4 0.11 members: jp_ocr_app, x11-gtk-lens-test, gtk_gdk_test, gtk4_dialogbox_test
│   └── gtk4 0.11.3 → glib 0.22.7, gdk-pixbuf 0.22.0, pango 0.22.6, pangocairo 0.22.0
│   └── gdk4-x11 0.11.0 (for XID queries)
├── No-GTK members: winit-test, dbnet-test, manga-ocr-test, sarashina-onnx-test, etc.
└── libraronity (workspace member in other repo)
```

All members share the same glib/gdk-pixbuf/pango generation (0.22.x), eliminating the dual-glib state. GTK3 0.18.2 is no longer a dependency in any workspace member. `gdk4-wayland` and `gdk4-win32` are deps of `gtk_gdk_test` only, pinned to 0.11.x.

---

## Before/After Patches — GTK3→GTK4 Migration Reference

These diffs are extracted from `feat/gtk4-upgrade-test` in the main `lenzu` crate.  
If your prototype has the same symptom, find the matching "Before" and apply the "After" pattern.

---

### Patch 1 — Lens always visible after GTK4 migration

**Symptom:** Lens window never hides; always on-screen regardless of Shift state.  
**Root cause:** GTK4 `ApplicationWindow` is WM-managed. `configure_window(-10000,-10000)` is silently rejected by the WM because WMs ignore off-screen ConfigureRequests for managed windows.  GTK3's `WindowType::Popup` set `override_redirect=True` automatically; GTK4 has no equivalent.

```diff
-// GTK3: WindowType::Popup auto-set override_redirect; WM never managed the window
-let window = gtk::Window::new(gtk::WindowType::Popup);
+// GTK4: must set override_redirect explicitly via x11rb BEFORE present()

+fn set_window_state(window: &gtk4::ApplicationWindow) {
+    let conn = match x11_conn() { Some(c) => c, None => return };
+    let surface = window.surface().unwrap();
+    let xid = surface.downcast::<gdk4_x11::X11Surface>().unwrap().xid() as u32;
+    let _ = WINDOW_XID.set(xid);
+    // override_redirect=1 bypasses WM; configure_window(-10000,-10000) is now honored
+    let cwa = ChangeWindowAttributesAux::new().override_redirect(1u32);
+    let _ = conn.change_window_attributes(xid, &cwa);
+    let aux = ConfigureWindowAux::new().x(-10000).y(-10000).stack_mode(StackMode::ABOVE);
+    let _ = conn.configure_window(xid, &aux);
+    let _ = conn.flush();
+}

-window.show();
+// Init order: realize() → set_window_state() → input_shape_clickthrough() → present()
+gtk4::prelude::WidgetExt::realize(&window);  // creates XID without mapping
+set_window_state(&window);
+input_shape_clickthrough(&window);
+window.present();
```

---

### Patch 2 — key combo detection broken (EventControllerKey silent failure)

**Symptom:** ESC, Shift+H, Shift+Tab do nothing after user focuses another window.  
**Root cause:** GTK4 `EventControllerKey` requires compositor keyboard focus. `override_redirect` windows never receive focus. Events arrive in X11 but GTK4's controller never fires them.

```diff
-// GTK3: connect_key_press_event dispatched X11 events regardless of focus
-window.connect_key_press_event(move |_, event| {
-    if event.keyval() == gdk::keys::constants::Escape { ... }
-    Inhibit(false)
-});

+// GTK4: passive X11 key grabs on root window — event-driven, zero idle CPU
+fn setup_key_grabs() -> bool {
+    let conn = match x11_conn() { Some(c) => c, None => return false };
+    let root = match root_window() { Some(r) => r, None => return false };
+    let lock_bits: [u16; 4] = [0, LOCK, MOD2, LOCK|MOD2];
+    let shift_bits = u16::from(ModMask::SHIFT);
+    for &lock in &lock_bits {
+        conn.grab_key(false, root, ModMask::from(lock),              KEYCODE_ESC, ASYNC, ASYNC);
+        conn.grab_key(false, root, ModMask::from(shift_bits | lock), KEYCODE_ESC, ASYNC, ASYNC);
+        conn.grab_key(false, root, ModMask::from(shift_bits | lock), KEYCODE_H,   ASYNC, ASYNC);
+        conn.grab_key(false, root, ModMask::from(shift_bits | lock), KEYCODE_TAB, ASYNC, ASYNC);
+    }
+    conn.flush();
+    true
+}
+// Called from init_x11() on first X11 connection.
+// poll_x11_events() drains Event::KeyPress in 16ms timer with rising-edge + 200ms debounce.
```

---

### Why XGrabButton actually consumes the event (not client-side filtering)

**Common misconception:** GTK has an event chain (`Propagation::Stop`, `event.set_handled()`) — maybe using one of those would prevent the browser from seeing the click.

**Why that cannot work:** Those are client-side filters.  By the time any GTK callback runs, the X server has already placed the `ButtonPress` event in the browser's connection queue.  GTK stopping propagation only prevents GTK's own widget tree from processing the event further — the browser's X11 window already has it and will act on it regardless.

**How `XGrabButton` actually works — routing, not filtering:**

`XGrabButton` registers a *passive grab* with the X server itself.  When the specified button+modifier combo is pressed, the X server:

1. Detects the hardware event
2. Checks: does any client hold a passive grab for this combo on the root window?
3. If yes → enters **active grab mode** and places the `ButtonPress` in **only that client's event queue** (our x11rb connection)
4. Every other client's queue — including the browser's — receives **nothing**

The routing decision happens once, inside the server, before any client is involved.  There is no "chain" and there is nothing to "pass down".  The event simply never arrives at the browser.

This is the same reason `XGrabKey` works for key combos: the X server routes `KeyPress` for `Shift+ESC` to our connection and nowhere else — the browser never sees it either.

**`GrabMode::ASYNC` is the non-freezing flag:**  Without it (`GrabMode::SYNC`), the X server would freeze all pointer events for every client until we called `AllowEvents`.  `ASYNC` means the server continues delivering events to other clients normally; it just re-routes our grab combo to us.  Use `ASYNC` for both `pointer_mode` and `keyboard_mode` in `grab_button`.

---

### Patch 3 — Shift+Click forwarded to browser (opens new tab)

**Symptom:** Shift+clicking Japanese text in the browser causes the browser to open a new tab/window while Lenzu also fires OCR — double-action, confusing UX.  
**Root cause:** The lens has an empty input region (click-through), so `Shift+Button1` passes straight through to the browser. `query_pointer` mask detected `is_shift_click` but couldn't prevent delivery.

```diff
-// Before: is_shift_click from query_pointer mask — fires every 16ms while held,
-// cannot consume the event (browser already received it)
-let btn1_bits = KeyButMask::BUTTON1.bits();
-let is_shift_click = (mask & shift_bits) != 0 && (mask & btn1_bits) != 0;
-let force_remote = is_shift_click && (mask & ctrl_bits) != 0;

+// After: XGrabButton passive grab — browser never receives Shift+Button1
+// Added to setup_key_grabs() alongside XGrabKey calls:
+for &lock in &lock_bits {
+    // Shift+Button1 — consumed by Lenzu
+    conn.grab_button(false, root, BUTTON_PRESS|BUTTON_RELEASE, ASYNC, ASYNC, NONE, NONE,
+        ButtonIndex::M1, ModMask::from(shift_bits | lock));
+    // Ctrl+Shift+Button1 — force-remote OCR
+    conn.grab_button(false, root, BUTTON_PRESS|BUTTON_RELEASE, ASYNC, ASYNC, NONE, NONE,
+        ButtonIndex::M1, ModMask::from(ctrl_bits | shift_bits | lock));
+}
+conn.flush();

-// poll_key_events() only drained KeyPress
-fn poll_key_events() -> Vec<(u8, u16)> { ... }
+// poll_x11_events() drains both KeyPress and ButtonPress from same connection
+fn poll_x11_events() -> (Vec<(u8, u16)>, Vec<(u8, u16)>) { ... }

-let key_events = poll_key_events();
+let (key_events, btn_events) = poll_x11_events();

+// After key combo block — derive from button events, not mask
+let is_shift_click = btn_events.iter().any(|&(btn, state)| {
+    btn == 1 && (state & shift_bits) != 0
+});
+let force_remote = btn_events.iter().any(|&(btn, state)| {
+    btn == 1 && (state & shift_bits) != 0 && (state & ctrl_bits) != 0
+});
```

---

### Known Open Issue — Lens occasionally "stuck" visible → FIXED (2026-06-22)

**Symptom:** After OCR completes, the lens window sometimes does not hide until the user toggles Shift.

**Root cause (identified):** `last_capture` is set at **click time** (before the 400ms screenshot sleep), not when the result is ready to display.  The `show_lens` condition is:

```
show_lens = shift_held || is_loading || (last_capture.elapsed() < result_display_secs)
```

When OCR is fast (e.g. local manga-ocr finishes in 1–2 seconds), `is_loading` goes false quickly but `last_capture.elapsed() < 5s` is still true — the display window started from the click, not from when the result arrived.  The user releases Shift expecting the lens to close, but `show_lens` stays true for up to `result_display_secs - OCR_time` more seconds.

Felt intermittent because it only "sticks" when OCR is faster than `result_display_secs`.  Slow OCR (>5s) hides immediately on completion; fast OCR hides only after the full 5-second window from the click.  Toggling Shift "fixed" it because by the time the user pressed and released Shift, 5+ seconds had elapsed.

**Fix:** Reset `last_capture = Instant::now()` inside the `glib::spawn_future_local` receiver when a **final** (non-preview) result arrives — both `Ok` and `Err` paths.  Display window now starts from result-ready time, not click time.

```diff
 Ok((results, meta)) => {
     if !meta.preview {
         s.is_loading = false;
+        s.last_capture = Instant::now(); // display window starts from result-ready
     }
     // ...
 }
 Err(e) => {
     s.is_loading = false;
+    s.last_capture = Instant::now(); // also reset on error so error msg stays visible
     // ...
 }
```

**Debounce interaction:** `last_capture` is also used for the 1-second new-capture debounce.  Resetting on result-arrival is safe — debounce becomes "1s since last result shown" instead of "1s since click", which is equally correct.