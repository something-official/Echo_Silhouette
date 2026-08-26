# Echo Silhouette

Echo Silhouette studies frame differencing, persistence, and additive compositing through a ghostly pointer/sample canvas. It represents the visual idea of a liquid trail without heavy segmentation or shaders.

## What this demonstrates

- Keeping a previous signal for temporal comparison
- Using alpha decay to build a persistent trail
- Mapping motion energy into color and radius
- Designing a useful result when camera input is unavailable

## Run it

Open `index.html` in a modern browser. For camera mode, serve the folder from localhost or HTTPS and choose **Start camera**. No npm, bundler, or build step is required.

## Browser and privacy notes

Camera permission is requested only after a user action, video-only constraints are used, frames are processed locally, and tracks stop on page exit. Pointer and sample modes remain available when permission is denied or tracking is unavailable. This is an educational visual lab, not a medical, security, or measurement-grade product.

## How to study this

Start with `index.html`, then inspect the `signalNow()`, `draw()`, and mode-specific renderer in `app.js`. Change one mapping at a time and keep the fallback understandable before adding a model or external dependency.

## License

Released under the MIT License. See [LICENSE](LICENSE).
