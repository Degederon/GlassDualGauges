# Changelog

## 2.0.2
- Security: gauge colours from the card settings (`color` and `colors`) are now escaped before they are drawn, in every style and in the editor's colour bar. A colour containing quotes or tags could previously add its own markup to the dashboard. Normal colours look exactly the same.
- Removed compiled Python files (`__pycache__`) that were accidentally included, and added them to `.gitignore` so they can't be included again.

## 2.0.1
- Ready for the HACS default list: automatic HACS and hassfest checks on every change, plus code owner and category in the integration manifest.
- Rings: the name above the big number no longer runs into the inner ring on smaller cards. Very long names now end in "…".
- README: one-click **Open in HACS** and **Add integration** buttons, a screenshot from a real Home Assistant, and new Privacy and Comments and feedback sections.

## 2.0.0
- Glass Dual Gauge is now an **integration** instead of a Dashboard app. It delivers the card to your dashboards and keeps it on the current version automatically, so there's no dashboard resource to add by hand.
- An app icon for the Marketplace and **Devices & services** (Home Assistant 2026.3 or later).
- When it starts, the integration removes old Glass Dual Gauge resources from the earlier Dashboard version or a manual copy, so the card only loads once.
- Deleting the integration also removes its dashboard resource.
- The card itself, its styles and the card name `custom:glass-dual-gauge` are unchanged.

To move from the Dashboard version, see "Moving from the Dashboard version" in the README.

## 1.5.0
- New Glass Heading card (`custom:glass-heading`): section titles with a glowing icon and subtitle that stay readable on dark backgrounds, even with Home Assistant in light mode.
- A colourful aurora wallpaper (`wallpapers/aurora.jpg`) made to show off the frosted glass.
- Both ready-made dashboards now use the wallpaper, Glass Headings and the dark glass look, so they look the same whether Home Assistant is in light or dark mode.

## 1.4.1
- `examples.yaml` is now a complete dashboard that works when pasted into the raw configuration editor. Every example runs in demo mode until you connect your own sensors.
- Demo mode uses a real sensor's name and unit when the entity exists.

## 1.4.0
- Demo mode: `demo: true` shows moving sample values, so gauges work without sensors.
- A ready-made demo dashboard (`demo-dashboard.yaml`) with all 13 styles in four groups on an aurora background.
- Every style now takes the same default size in Sections dashboards, so cards line up in neat rows.
- Much fuller step-by-step setup in the README, from installing to building your own dashboard.

## 1.3.1
- Fits Home Assistant's Sections dashboards: the card reports a sensible default size and shrinks the gauge to fit smaller cells instead of clipping.
- The colour key on half-circle gauges moved below the gauge, so the title is never cut short.

## 1.3.0
- `swap_gauges` is now `flip`.
- Removed leftover colour and layout aliases. Use `colors`, `color_mode` and `primary`.
- License is MIT under Degederon.

## 1.2.0
- 12 new styles alongside the rings: Orbit, Liquid, Butterfly, Segments, Pulse, Needles, Spiral, Moon, Dot grid, Bloom, Capsules and Tape (`style:`).
- Style picker in the visual editor, with a live thumbnail of each design in your colours.
- The editor only shows options that apply to the chosen style, and names each section after what it controls.
- Liquid and Pulse animate gently, and stop when reduced motion is on.

## 1.1.0
- Ring thickness for each ring (`thickness`) and the space between them (`ring_gap`), with sliders in the visual editor.
- New colour panel in the visual editor: one colour or colours that change with the value, colour pickers, swatches, add/remove colours, blending, and quick palettes, with a live preview strip.
- Ring background colour (`track_color`).
- The centre readout scales down when thick rings leave less room.

## 1.0.0
- New card: two values on one frosted-glass gauge, drawn as crisp SVG rings.
- Smooth animated arcs with a soft glow and a knob at the current value.
- Clear centre readout: one value large, the other below it with a colour dot.
- Gauge shapes: full circle, 300°, 270°, 240° or half circle.
- Colour ranges (stepped or blended), zones, markers with labels, and fill-from-zero for values that go negative.
- Follows Home Assistant's light or dark mode, or set it yourself. Plain style available for non-glass dashboards.
- Visual editor in the dashboard.
- Tap a ring or a value to open its history.
