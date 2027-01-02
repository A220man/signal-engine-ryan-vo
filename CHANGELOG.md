# Changelog

## 1.14.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.13.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.12.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

### Added
- Shop bend-table deduction lookup (`UnfoldService._bend_allowance`): a user-supplied
  `bend_table` (`{thickness: {radius: {angle_deg: deduction}}}`) now drives bend
  allowance, snapping to the nearest key within 5% and falling back to the
  K-factor formula with a warning on a miss or negative deduction. Previously the
  table was accepted but ignored.

### Known Issues
- 14 backend tests skipped (fixture limits); pytest-asyncio/pytest collection
  incompatibility requires `-p no:asyncio`. See STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

### Fixed
- Thickness detection in unfold engine: use true face centroids (via GProp) instead of plane coordinate origins; weight thickness votes by face area to prefer sheet faces over side faces.

### Known Issues
- 15 backend tests skipped due to test fixture limitations (build123d fillet creates single cylindrical faces; service expects inner/outer pairs). See STATUS.md.

Partial code published for continued development. Known issues: STATUS.md.
## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-10-21

### Added
- Sheet-metal unfold engine (`cadgen.unfold`) with deterministic geometric algorithm
- Thickness detection from parallel planar face pairs with opposite normals
- Bend detection from coaxial cylindrical face pairs (radius diff = thickness)
- Bend allowance calculation: K-factor formula `BA = θ·(r + K·t)` and bend table support
- Flat pattern generation via OCC Boolean union + kerf offset
- Bend line output for DXF BEND layer
- Per-bend records: angle, direction, inside radius, allowance, flange lengths, nearest cut distance
- Explicit refusals: non-sheet solids, variable thickness, hems, curls, conical bends, collisions
- FastAPI backend with `/api/unfold` endpoint (STEP upload → flat pattern + DXF)
- React + TypeScript + Vite frontend with drag-and-drop upload, SVG preview, bend details
- OIDC/Keycloak authentication with demo mode for local development
- Dockerfiles (backend/frontend) and docker-compose with Keycloak
- CI workflow: backend pytest, frontend typecheck/build/test, Docker builds
- Comprehensive test suite: 12+ backend tests, 3+ frontend tests
- Volume conservation validation (U-channel: 1.013 ratio)

### Security
- PKCE authorization code flow with state+nonce
- HttpOnly SameSite cookies with CSRF protection
- Demo mode binds localhost; refuses in production
- LLM keys server-side only; never logged
- File upload validation and size limits

### Documentation
- README with architecture diagram, API reference, AI/ML evaluation section
- Provider configuration table (OpenAI, LiteLLM, OpenRouter, Ollama, Anthropic, Gemini)
- SAML/Keycloak setup instructions
- MIT License