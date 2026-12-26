# ttkbootstrap 2.2.12 — notable changes

Changes since **2.2.11**.

| Area                                             | Kind |
|--------------------------------------------------|------|
| **`ToastNotification.show_toast` called again**  | Fix  |

No API breaks.

---

## `ToastNotification.show_toast` called again *(Fix)*

Showing a toast that was still open left the first popup on screen for good, and
showing it during the fade-out closed the new popup at once. The new popup now
replaces the old one. (#1384, by @M-Colley)
