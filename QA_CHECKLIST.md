# BEYOND final QA checklist

## Verified in the packaged source

- [x] Preserved the existing BEYOND prototype structure and workflows.
- [x] Restored the warm heritage palette: ivory, burgundy, palm green, muted gold, terracotta and slate.
- [x] All 9 seeded product/experience records point to 9 different bundled image files.
- [x] All 9 seeded product/experience IDs have different Lucide icons.
- [x] Product cards use their own local photos; business detail cards use the same updated offering photos.
- [x] Business workspace has a photo replacement control for every seeded product/experience. Uploads are resized and stored in local browser demo state.
- [x] Feedback workspace shows individual sample responses, service/quality/experience averages, an overall average, the most-loved theme, repeated improvement theme and suggested next step.
- [x] Fictional feedback is explicitly marked as demo sample content; theme detection is explicitly described as local keyword matching, not a live AI model.
- [x] Feedback theme is called repeated only when at least two separate comments mention it.
- [x] The six destination galleries contain 21 unique image URLs, with captions, credits and source-page links.
- [x] Gallery and discovery-card image failures have a clear unavailable-photo treatment; gallery source links remain available.
- [x] Passport inventory remains 12 seeded records: 6 destination stamps and 6 business stamps.
- [x] CSS parser reports no stylesheet syntax errors.
- [x] TypeScript transpilation reports no TS/JSX syntax diagnostics.
- [x] ZIP archive integrity is checked before delivery.

## Not verified in this environment

- [ ] Full `npm install` — attempted, but timed out reaching the npm registry.
- [ ] Full `npm run build` — could not run because the project dependencies were unavailable.
- [ ] Live browser interaction and responsive screenshot review — requires the app to run after dependencies are installed.
- [ ] Production backend, real AI integration, authentication, secure QR redemption, cloud photo storage and cross-device sync — intentionally outside this local prototype.

## Before publishing

Import the ZIP into StackBlitz, run `npm install` and `npm run build`, then manually test the visitor, business, staff and admin demo roles in English and Arabic on mobile and desktop. Replace fictional business listings, prices, sample feedback and generated product photos with approved real content before presenting the project as a live service.
