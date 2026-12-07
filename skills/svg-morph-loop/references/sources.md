# Sources

- Original work. Distilled from building `SantaLoader` (snowball → snowman → tree → star → gift → Santa's hat) in chermdev's portfolio-2026, `apps/web/src/components/santa/Art.tsx`, December 2026. Retained: one focal path, equal-point resampling, a single SMIL timeline, per-scene motion and details, reduced-motion still frame, frame-by-frame verification. No third-party code was adapted.
- Terminology: "Morph", "Loop" and "Spatial consistency" as defined in the animation-vocabulary glossary (Emil Kowalski's animation vocabulary).
- Browser support, checked December 2026: animating the CSS `d` property with `path()` is not supported in Safari (iOS versions through 27.2 are listed as unsupported on caniuse; MDN marks the property as not Baseline). Recheck before relying on CSS `d` animation instead of SMIL.
  - https://caniuse.com/mdn-css_properties_d
  - https://developer.mozilla.org/en-US/docs/Web/CSS/d
