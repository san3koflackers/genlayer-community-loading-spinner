# GenLayer Community Loading Spinner

An original, lightweight loading spinner concept created for the GenLayer Portal community spinner mission.

## Concept

The animation uses four layered directional forms rotating around a central point. The changing opacity creates a sense of continuous adjudication, movement, and convergence while keeping the mark recognizable at small sizes.

The design is intentionally minimal so it can work as a repeated loading state across portal pages without becoming visually distracting.

## Features

- Original SVG animation
- Infinite, smooth loop
- Works on light and dark backgrounds
- No JavaScript or external dependencies
- Scales cleanly from favicon-sized UI elements to larger loading states
- Uses `currentColor` for the neutral layer and a purple gradient for the accent
- Accessible SVG title and image labels included in the demo

## Files

- `spinner.svg` — production-ready animated SVG
- `demo.html` — standalone light/dark preview
- `LICENSE` — MIT license

## Usage

```html
<img
  src="spinner.svg"
  width="48"
  height="48"
  alt="Loading"
/>
```

You can also inline `spinner.svg` directly into a web page when inline SVG is preferred.

## Design note

This is a community-created concept and is **not an official GenLayer logo asset or an official Foundation design**. It is intended as a contribution for the GenLayer Portal spinner mission.

GenLayer: https://genlayer.foundation/
GenLayer Portal: https://portal.genlayer.foundation/

## Accessibility

The spinner is decorative in most loading contexts. When used as a status indicator, pair it with accessible text such as `aria-live="polite"` or an appropriate loading status.

## License

MIT. See `LICENSE`.
