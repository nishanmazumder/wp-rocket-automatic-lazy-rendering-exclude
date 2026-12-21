
# WP Rocket | Dynamic Popup Compatibility

This helper keeps the bti Popup Slider and enquiry form styles available
when WP Rocket applies Remove Unused CSS. It also preserves the inline
fallback styles for the hero video, Popup Builder and Fancybox.

## Install and verify

1. Replace the existing helper in `wp-rocket-automatic-lazy-rendering-exclude`
   and confirm version 1.2.5 is active. Keep Remove Unused CSS enabled.
   The forms and slider need no additional CSS safelist entries.
2. Run **Clear Used CSS** once in WP Rocket. Clear the page cache and purge
   affected URLs from any CDN or hosting cache that serves cached HTML.
3. Visit the homepage and [Silvi](https://btibd.com/property/silvi/) signed
   out or run preload. Allow time for Used CSS generation, then reload each
   page. Check both desktop and mobile because they can have separate caches.
4. In page source, look for `wpr-usedcss` and the `bti-popup-slider-css`
   stylesheet link together. Confirm the link loads `assets/popup-slider.css`
   successfully and the `bti-dynamic-popup-compatibility` style block has CSS.
5. Check the popup colors, arrows, dots, video and close button. If the popup
   has already appeared this session, use the site's manual popup trigger
   or a fresh private session.
6. On Silvi, confirm that `bti-msf-engine-styles` still contains the
   767px media query after `wpr-usedcss` appears. Open Schedule a Visit
   and check both steps. At 767px and below, fields should stack and
   Submit should appear above Back. At 768px and above, the fields should
   use two columns. Check the phone country selector on the second step.

Clear Used CSS and cached HTML again if you remove or roll back the helper.

## How it works

WP Rocket can replace even a safelisted stylesheet with an inline snapshot.
The popup uses a template and adds controls after interaction. Keeping the
original file lets those controls use the same CSS as the rest of the slider.

- `rocket_exclude_css` keeps the slider file out of CSS minification.
- `rocket_rucss_external_exclusions` keeps the slider and international phone
  stylesheet links in optimized HTML wherever WordPress enqueues them.
- `rocket_rucss_inline_atts_exclusions` preserves the styles for
  `[bti_multistep_form]`, `[bti_bashundhara_enquiry]`, the phone control
  and this helper's fallback block.
- `rocket_rucss_skip_styles_with_attr` tells the generator to omit these
  sources from new snapshots. Keep the matching HTML exclusions in place.
- `rocket_rucss_safelist` retains Schedule a Visit and Fancybox selectors.
  For Automatic Lazy Rendering exclusions, add a distinctive HTML fragment
  to `wpr_alr_exclusions()`.

See WP Rocket's [Remove Unused CSS guide](https://wp-rocket.me/docs/remove-unused-css/),
[Used CSS filters](https://github.com/wp-media/wp-rocket-helpers/tree/master/rucss/wp-rocket-modify-used-css)
and [Automatic Lazy Rendering guide](https://docs.wp-rocket.me/article/1835-automatic-lazy-rendering).
