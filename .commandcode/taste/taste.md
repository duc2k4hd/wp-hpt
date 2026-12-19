# Taste

## Debugging workflow
- When a reported bug is "still there after the fix," stop tweaking the same spot: verify the whole end-to-end chain first — server-level config (e.g. `.htaccess`), every related hook/redirect in application code, and caching — before editing. User pushes back hard on repeated near-identical patches. Confidence: 0.65
