# TurboRocket Cache Releases

Public release distribution repository for **TurboRocket Cache** (`v1.0.0`+).

WordPress installations with an active Gumroad license automatically fetch 1-click plugin updates from the latest GitHub Release in this repository.

- **Latest Release:** `v1.1.0`
- **Product Page:** https://codebodh.gumroad.com/l/turborocket-cache
- **5-in-1 Bundle:** https://codebodh.gumroad.com/l/codebodh-wp-suite
- **Price:** $49 USD / website / year
- **Author:** CodeBodh (https://codebodh.com/)

## Changelog

### v1.1.0
- Fixed Flash of Unstyled Content (FOUC) caused by unguarded asynchronous CSS loading without Critical CSS.
- Added 3-tier **CSS Delivery Mode** selector under **JavaScript & CSS**: **Safe** (recommended & default), **Balanced**, and **Advanced**.
- Added FOUC protection controls: **Preserve Main Theme CSS**, **Preserve Child Theme CSS**, **Preserve Above-the-Fold Styles**, and **Exclude Critical Stylesheets**.
- Preserved original stylesheet `id`, `media`, `crossorigin`, and `integrity` attributes plus `<noscript>` fallbacks on async CSS.
- Added essential JS protection (theme init, light/dark mode, navigation, mobile drawers, `type="module"` scripts) and **Cloudflare Rocket Loader Compatibility** (`data-cfasync="false"`).
- Added automatic, reversible settings migration from `v1.0.x` and WP Rocket imports (clearing hidden legacy `async_css`/`remove_unused_css` flags).
- Added **Critical CSS Status**, **Clear Optimized Assets**, **Reset Optimization Settings**, and **Restore Pre-Migration Backup** controls.
- Added dismissible inactive-license admin notice, proxy-aware HTTPS detection (Cloudflare/Traefik/Coolify), and `/ads.txt` + `/wp-json/` cache bypasses.

### v1.0.1
- Excluded `/robots.txt`, `/llms.txt`, and `.xml`/`.xsl` sitemaps from page caching.
- Auto-triggered cache preloading after MCP `turborocket_clear_cache` when `manual_preload` is enabled.

### v1.0.0
- Initial public release with static page caching, CSS/JS/media optimization, database cleanup, CDN, Heartbeat control, Cloudflare Add-on, WP-CLI, WordPress MCP, and Gumroad licensing.
