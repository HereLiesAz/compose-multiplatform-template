# Compose Multiplatform Template

Compose Multiplatform application starter using the current AGP 9 project structure.

## Modules

- `shared` — common Compose UI, Android KMP library target, and desktop JVM target
- `androidApp` — Android application entry point
- `desktopApp` — desktop application entry point and native packaging

## Stack

- Android Gradle Plugin 9.4.1
- Kotlin 2.4.20
- Compose Multiplatform 1.12.0
- Android API 37 / minSdk 28

Rename the `com.hereliesaz.templatempp` namespaces before shipping.

## Workflows

`.github/workflow-request.yml` records desired automation, not active bindings. Submit new non-CI implementations for [central review and onboarding](https://github.com/HereLiesAz/workflows/blob/main/docs/REPOSITORY_ONBOARDING.md). Ordinary CI runs in this repository; when adding CI, use the optional `HereLiesAz/workflows/.github/actions/ci-report@main` report step with `id-token: write`. The Worker routes admitted central workflows directly; reviewed CodeQL alone may overflow to the secondary executor. Releases and credentials stay primary. Do not add dispatch proxies or copy central secrets.

Read [workflow outcomes](.github/workflows/README.md) and [live progress](https://github.com/HereLiesAz/workflows/blob/main/docs/WORKFLOW_OUTCOMES.md#live-progress-subscriptions); use badge JSON for the exact execution and attempt, not the hand-off tracker. After cloning, verify the badge URL uses the new repository ID. Central archives follow the origin; local CI logs remain in native Actions.
