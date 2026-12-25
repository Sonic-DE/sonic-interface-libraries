# Sonic Interface Libraries Release Notes

The foundation SonicDE's desktop shell is built on: it draws your panels, widgets, pop-ups and tooltips and gives them their themed look.

## Unreleased

- The top and bottom bars of pop-ups, such as the search bar and the buttons along the bottom of the application launcher, are now as see-through as the rest of the pop-up in the Silver, default and Breeze desktop themes.
- The Silver Light and Silver Dark desktop styles follow the new transparency settings for panels, pop-ups, tooltips and desktop widgets.
- Window previews in taskbar tooltips now work when the desktop draws with Vulkan or with software OpenGL, such as in virtual machines, instead of showing only the application's icon.
- Settings pages and other programs that use the desktop theme no longer crash when they run without a display, for example in automated tests.
- Messages from the desktop's panels, widgets and pop-ups now go to SonicDE's usual log files.
- Behind the scenes: pop-ups can leave their own background out behind a widget that draws a see-through one, a widget can keep its panel to itself, and a widget can leave keyboard shortcuts to its panel.

## 6.8.2 (2026-11-10)

- Now presents itself with SonicDE names and identity throughout the desktop.
- The default desktop theme follows your colour scheme and accent colour again, instead of fixed colours. The Silver Light and Silver Dark themes keep their own colours.
- Behind the scenes: new developer documentation pages.

## 6.8.0 (2026-10-20)

- Behind the scenes: a small code cleanup.

## 6.7.5.1 (2026-09-14)

- Behind the scenes: internal code tidy-up.

## 6.7.5 (2026-09-12)

- Fewer legacy compatibility packages are needed: SonicDE's desktop no longer depends on the old Plasma and Qt 5 support libraries.

## 6.7.4.1 (2026-08-25)

- Silver Light is now the default desktop theme.

## 6.7.4 (2026-08-03)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.7.3.2 (2026-08-02)

- The KDE logo has been replaced with the SonicDE logo throughout.

## 6.7.3.1 (2026-08-01)

- SonicDE's own Silver theme replaces Breeze as the base and default look.
- Behind the scenes: shared code formatting settings.

## 6.7.3 (2026-07-14)

- Behind the scenes: improved code formatting and developer tooling.

## 6.7.2 (2026-06-28)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.7.1 (2026-06-23)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.7.0 (2026-06-19)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.6.5 (2026-05-12)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.6.4 (2026-04-07)

No SonicDE-specific changes in this release; it brings the package up to date with upstream.

## 6.6.3.1 (2026-03-22)

- Fixed panels and tooltips appearing in the wrong place on screen.
- Behind the scenes: developer tooling support.

## 6.6.3 (2026-03-17)

- Streamlined for SonicDE's X11 desktop: Wayland dependencies have been removed.
