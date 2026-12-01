# Custom Rust installer

Read only when the project is a Rust app and the user has requested or accepted the installer option. Reuse the agreed app identity and shipping requirements. Resolve the target OS, architecture, installation scope, and delivery format from the project; ask only about consequential gaps.

## Build the installer

Implement the custom installer executable and its UI in Rust, reusing suitable project tooling. Choose a maintained, free UI approach appropriate to the target OS; use its official documentation for implementation details. Do not silently substitute a stock wizard or require the user to author a splash in a separate editor.

Match the app's type, colours, icon, and visual character. Present clear progress, useful failure messages, and a completion state that offers to launch the app. A branded still is sufficient; animation is optional. Installation settings should exist only when the delivery requirements need them.

Keep the build reproducible with one project-local release entry point. It should build the correct release payload, assemble the installer, fail on errors, and identify the produced artifact. Reuse installed toolchains. Do not embed developer paths or depend on files from the development checkout at install time.

Stage and validate the payload before replacing an existing installation. Constrain extraction and cleanup to the intended install location, handle an app already running, and avoid leaving a partial installation as usable. Request elevated privileges only when the chosen installation scope requires them. Implement the target OS's uninstall integration; preserve user-created data unless its removal is explicitly requested.

## Verify the delivery

Use an isolated test location, VM, or equivalent suitable environment. Exercise a fresh install, launch, and uninstall; verify replacement when supporting an existing installation. Inspect the installer at normal size and test a representative failure. Confirm that its payload runs without the developer's checkout. State which checks could not run.

Portable archives, updates, delta packages, code signing, and publishing are separate shipping requirements. Include them when requested or already agreed; do not make them prerequisites for a custom installer. Preserve existing signing requirements and describe the actual signing status. Produce local artifacts unless publication is authorized. Report output paths, size, supported targets, and verification results.
