# GymClick

GymClick is a modified version of [openGym](https://github.com/DuarteSantos8/openGym),
© Duarte Santos, licensed under the GNU AGPL v3.0 (see [LICENSE](LICENSE)). GymClick keeps that
licence: its full source, with every change, is this branch:
<https://github.com/Cazubii/opengym/tree/gymclick>.

"openGym" is the name of the original project. GymClick is not the openGym project and is not
endorsed by its maintainer.

## What GymClick changes

- Hosted on Vercel with Neon Postgres as the data store (`deploy/vercel/`).
- Social: unique @handles, follow requests the followed person approves, profiles and a feed of
  approved people's workouts (`api/community.js`, `frontend/src/views/Social.jsx`).
- Unique profile names (`UNIQUE_NAMES=1`).
- The GymClick name and orange accent, applied at build time (`deploy/vercel/brand.mjs`).

## Exercise media

The exercise stills and animations in `catalogue/media/` are licensed by Gym visual to openGym
only (see [NOTICE.md](NOTICE.md)). GymClick does not ship or serve them; exercises show a plain
icon instead.

## Keeping up with openGym

The `gymclick` branch is openGym's `main` with GymClick's commits on top. To take in new openGym
releases, merge `upstream/main` (github.com/DuarteSantos8/openGym) into `gymclick`, run the tests,
and deploy.
