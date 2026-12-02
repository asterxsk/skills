# Custom Rust installer

Read only when the project is a Rust app and the user has requested or accepted the installer option. Reuse the agreed app identity and shipping requirements. Resolve the target OS, architecture, installation scope, and delivery format from the project; ask only about consequential gaps.

## Build the installer

Implement the custom installer executable and its UI in Rust, reusing suitable project tooling. Choose a maintained, free UI approach appropriate to the target OS; use its official documentation for implementation details. Do not silently substitute a stock wizard or require the user to author a splash in a separate editor.

Match the app's type, colours, icon, and visual character. Present clear progress, useful failure messages, and a completion state that offers to launch the app. A branded still is sufficient; animation is optional. Installation settings should exist only when the delivery requirements need them.

Keep the build reproducible with one project-local release entry point. It should build the correct release payload, assemble the installer, fail on errors, and identify the produced artifact. Reuse installed toolchains. Do not embed developer paths or depend on files from the development checkout at install time.

Stage and validate the payload before updating an existing target directory. Constrain extraction and cleanup strictly to the chosen install directory, handle an app already running, and avoid leaving a partial installation as usable. Default to per-user, non-elevated installation; include elevated machine-wide support in the authored installer code only when the user explicitly requires it. Support clean uninstallation of app files while preserving user-created data unless removal is explicitly requested.

## Verify the delivery

Verify only inside an isolated, unprivileged scratch directory (never against an existing host installation or system-wide directory, and never request elevated privileges or modify host OS services during agent verification). Exercise a fresh per-user install, launch, update, and uninstall inside that isolated directory, inspect the installer UI at normal size, and test a representative failure. Confirm that its payload runs without the developer's checkout. Leave any elevated or host-level OS integration checks to the user and state which checks were deferred.

Portable archives, updates, delta packages, code signing, and publishing are separate shipping requirements. Include them when requested or already agreed; do not make them prerequisites for a custom installer. Preserve existing signing requirements and describe the actual signing status. Produce local artifacts unless publication is authorized. Report output paths, size, supported targets, and verification results.
