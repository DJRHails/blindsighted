# Blindsighted contributor instructions

Use the [README](README.md) for setup and [ARCHITECTURE.md](ARCHITECTURE.md) for the iOS app, optional API, and LiveKit agent boundaries and data flow.

## iOS

Follow the [iOS setup guide](ios/README.md#prerequisites) for Xcode, Swift, device setup, and dependencies. For command-line builds from `ios/`, use the `Blindsighted.xcodeproj` project and `Blindsighted` scheme. Specify `-sdk iphonesimulator` and an installed simulator destination for a simulator build or `-sdk iphoneos` for a device build.

New Swift files under `ios/Blindsighted/` must be registered with the app target in the Xcode project. Use Xcode or install the `xcodeproj` gem with `gem install xcodeproj --user-install` and run the following from `ios/`. Swap the group and file for the new source. App groups include `Blindsighted/Utils`, `Blindsighted/ViewModels`, `Blindsighted/Views`, and `Blindsighted/Views/Components`.

```bash
ruby -r xcodeproj -e '
project = Xcodeproj::Project.open("Blindsighted.xcodeproj")
group = project.main_group.find_subpath(ARGV.fetch(0), false)
file = group.new_reference(ARGV.fetch(1))
project.targets.first.add_file_references([file])
project.save
' Blindsighted/Utils FILE.swift
```

Copy [Config.xcconfig.example](ios/Config.xcconfig.example) to `ios/Config.xcconfig` and use your own configuration. Keep the local file out of Git. [The Xcode project](ios/Blindsighted.xcodeproj/project.pbxproj) already references it for Debug and Release. [LiveKitConfig](ios/Blindsighted/Utils/LiveKitConfig.swift) reads the values from `Info.plist`. Manual mode needs a server URL, dev token, and room name. API mode needs an API base URL and a blank dev token.

Use native SwiftUI views for UI. Prefer `ShareLink` and `PhotosPicker` for sharing and selection. UIKit types such as `UIImage` can still serve as data, and Core Graphics and AVFoundation are appropriate when SwiftUI lacks a counterpart. Use observable view models in `ViewModels/` and keep UI declarative.

### Appearance and accessibility

Accessibility is a core requirement. Keep the entire flow usable with VoiceOver. For concrete examples, see [CircleButton](ios/Blindsighted/Views/Components/CircleButton.swift) and [MainAppView](ios/Blindsighted/Views/MainAppView.swift).

- Give every icon-only button an accessibility label and describe what activating buttons does in a hint. Label menus and tabs with their purpose. Make disabled controls and their unavailable state clear.
- Include text or a VoiceOver description for status indicators that use color. Hide decorative icons and label informative images, including video frames. Label loading indicators with what is being awaited. For frequently changing status values, expose the value and use the `.updatesFrequently` trait where appropriate.
- Hide conditional controls from accessibility when visually hidden. Combine related text and imagery into one accessible element or contain related controls as a group. Keep decorative imagery hidden when the group supplies the meaning.
- Support Dynamic Type with semantic fonts. Use adaptive SwiftUI colors such as `.primary`, `.secondary`, and `.tertiary`. Avoid fixed white or black view backgrounds. Use transparent overlays when a tint is needed.
- Before committing UI changes, test the full flow with VoiceOver, light and dark appearances, the largest Dynamic Type setting, and Reduce Motion. Verify that color alone carries no information.

If Swift Package Manager fails to resolve the Meta SDK, resolve package versions in Xcode and clean the build folder. If necessary, manually add the Meta package at the version in [Package.resolved](ios/Blindsighted.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved) and select `MWDATCore` and `MWDATCamera`. Clear this project's Derived Data from Xcode if package resolution is still stuck. For language-version mismatches, check the installed toolchain and the target's Swift Language Version in Build Settings.

## API

Use the [API setup and development guide](api/README.md#setup). Run the lint, formatting, and type checks in `api/`, and fully type function signatures. The [project configuration](api/pyproject.toml) defines Ruff and Python settings. Use FastAPI dependency injection via `Annotated` and `Depends` for service clients, as in [the sessions router](api/routers/sessions.py). Keep service clients request-scoped.

Use `uv run alembic` from `api/`. You can generate revisions and inspect the current revision or history. Leave applying migrations to the user. For a local container, build `api/Dockerfile` from `api/` and pass the local `.env` and port 8000 when running it.

## Releases

The [PR workflow](.github/workflows/pr-checks.yml) lists CI checks. The [release workflow](.github/workflows/release.yml) is triggered by version tags. To prepare an iOS archive, use Product → Archive in Xcode and choose the distribution method in Organizer.
