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

The `XGrabKey` approach has been successfully implemented in the production `lenzu` crate ([`main.rs`](https://github.com/CodeMonkeyNinja/lenzu/blob/trunk/lenzu/src/main.rs)):

- **Passive grabs registered** for ESC, Shift+ESC, Shift+H, Shift+Tab on the X11 root window, with NumLock/CapsLock lock-modifier variants (4 combos × 4 lock states = 16 total `XGrabKey` calls).

- **Event polling** replaces `XQueryKeymap` — `poll_key_events()` drains `x11rb::Event::KeyPress(KeyPressEvent)` from the connection buffer each 16ms tick, with no round-trip overhead.

- **Rising-edge + debounce** — 200ms debounce prevents auto-repeat double-trigger while maintaining responsive feel.

- **Shift detection** uses the `state` field of `KeyPressEvent` directly (`KeyButMask::SHIFT`) rather than the coarse pointer-mask fallback.

The implementation compiles against `gtk-rs 0.18` (GTK3) since the main crate is still on the terminal GTK3 binding, but the same technique works identically with `gtk4-rs` / `gdk4-x11` — the `x11rb` connection is independent of GDK.

**Key insight validated:** By opening our own `RustConnection` (via x11rb), we bypass GDK's event system entirely for hotkeys. The passive grabs deliver KeyPress events to our connection even though the GTK/GTK4 window never receives focus. No GDK API or GTK controller was harmed.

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

### Key Combo Architecture (Invariant 5)

**Constraint:** ESC, Shift+ESC, Shift+H, Shift+Tab must be detectable without the lens window having keyboard focus.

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
| Final (current) | X11 passive key grabs (`XGrabKey`) on root window — event-driven, zero idle CPU | ✅ Implemented |

Standard Linux/evdev X11 keycodes used (stable across keyboard layouts): ESC=`9`, H=`43`, TAB=`23`.

### Summary: GTK3 vs GTK4 Mechanism per Invariant

| Invariant | GTK3 mechanism | GTK4 mechanism |
|-----------|---------------|----------------|
| WM bypass (override_redirect) | `WindowType::Popup` auto-sets it | `change_window_attributes(xid, override_redirect=1)` via x11rb, before `present()` |
| Click-through (empty input region) | `input_shape_combine_region(None)` | `surface.set_input_region(Some(&empty_region))` |
| Never unmap (hide off-screen) | `move_window(-10000,-10000)` + `conn.flush()` | Same |
| Pointer state (shift/button detection) | `query_pointer` polled in 16ms timer | Same |
| Key combos (ESC/H/Tab) | GDK root event filter or `query_keymap` | X11 passive key grabs (`XGrabKey`), polled from x11rb connection |
| Init order | Set hints → `show()` | `realize()` → set attrs → `present()` |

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