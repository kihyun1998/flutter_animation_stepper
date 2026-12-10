# Release

## What it is
Publishing the package to pub.dev: the version and metadata in `pubspec.yaml`, the `CHANGELOG.md` entry, the README that pub.dev shows, and the `LICENSE`.

## Governing decisions
- [`docs/agents/thegraph.md`](../../agents/thegraph.md) names `pub-ready` as the release bar.

## Design model
From reading the repo:
- The version lives in `pubspec.yaml` and is repeated by hand in the README install snippet and the Riverpod example (`flutter_animation_stepper: ^<version>`); a release updates both.
- `CHANGELOG.md` has one section per version, newest first; a breaking release carries "Breaking Changes" and "Migration Guide" sections (2.0.0).
- `pubspec.lock` is not committed at the root (`.gitignore`, `/pubspec.lock`).
- There is no CI.
- **Publishing runs in `.github/workflows/publish.yml`, and pushing the tag is the publish command.** A pushed `v<version>` tag starts it; the version must equal `pubspec.yaml`'s. It waits for approval in the GitHub environment `pub.dev`, then runs `flutter pub publish --dry-run` and `flutter pub publish --force` on a clean checkout with an OIDC token from `dart-lang/setup-dart`. pub.dev accepts only runs started by a tag push, and only where the package's admin page enables publishing from GitHub Actions for this repository with tag pattern `v{{version}}` and requires that environment (dart.dev/tools/pub/automated-publishing, read 2026-12-10).

## Code
- `pubspec.yaml`
- `CHANGELOG.md`
- `README.md`
- `LICENSE`
- `.github/workflows/publish.yml`

## Reference behaviour
**None.**

## Cross-cutting invariants
**None.**

## Blast radius
- [Public API](public-api.md): the README documents the API by example; an API change leaves the README wrong until it is updated.
- [Dependency upkeep](dependency-upkeep.md): raising a root dependency floor narrows consumers' resolution and so is a release decision (issue #1).
- [Example app](example-app.md): it is what the README's examples are drawn from.

## Known holes / open
- The README's "With Custom Theme" example passes `completeColor`, `loadingColor`, `iconSize` and `lineHeight` to `AnimationStepperTheme`, and "With Loading Indicator" passes `loadingStep` to `AnimationStepper`; none of these exist in the code at the synced-at commit (the real names are `completedColor`, `lineThickness`, `isLoading`).
- **The publish workflow has not run yet** (added 2026-12-10). dart.dev documents only Dart packages; whether `flutter pub publish` picks up the token `setup-dart` writes shows at the first tagged release, and whether pub.dev's admin page and the `pub.dev` environment are set up shows only on pub.dev and in the repository's settings.
- **There is no Dependabot config**, so nothing watches the publish workflow's action versions; whether to add one is the maintainer's call (2026-12-10).
