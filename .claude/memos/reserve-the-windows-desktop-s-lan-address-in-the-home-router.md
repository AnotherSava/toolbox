---
created: 2026-12-01 05:22:23
---

# Reserve the Windows desktop's LAN address in the home router's DHCP

Parsec over Tailscale depends on it: the desktop advertises only its current LAN address as a /32 tailnet route (approved 2026-12-01; `tailscale debug prefs` on the desktop shows it under `AdvertiseRoutes`). Why a new lease breaks Parsec, and how to re-advertise and re-approve the route if it happens before the reservation is made, are in the global learning `parsec-over-tailscale.md` ("The fix" and "Keeping it working").
