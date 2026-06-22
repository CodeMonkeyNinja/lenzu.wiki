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

**Relevant docs:**
- [lenzu-desktop-issues.md](lenzu/lenzu-desktop-issues) — main crate blocker analysis
- [prototypes-desktop-issues.md](prototypes/prototypes-desktop-issues) — prototype cross-reference and workaround table