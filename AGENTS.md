# AGENTS.md: FastHello

Notes for AI agents and contributors. Read this before changing anything.

> Template note: run `./prepare.sh <crate> <DisplayName> <github-owner>`, then rewrite "What this is" and "Open items" for the real app.

## What this is

A **light and fast** Linux desktop app in Rust + Slint. Priorities: fast start, low memory, simplicity.

FastHello is two things: a working app (the Hello page, the Widgets sandbox, Preferences/About) and the **starter kit** every Fast app is copied from (`prepare.sh`). It is the master of the shared files listed under Layout. The text a new app must rewrite is marked `EDIT`, and the "Start your own app" blocks (`<!-- template:start/end -->` in `README.md` and `docs/site/index.html`) are removed by `prepare.sh`.

## Layout

```txt
Cargo.toml                workspace, release/fast profiles
crates/core/              UI-independent logic (settings.rs). No Slint here, so a CLI can reuse it
crates/app/               Slint UI + main.rs; build.rs compiles ui/ and bundles translations/
crates/app/src/instance.rs  one window: a second start sends `show` over `$XDG_RUNTIME_DIR/<crate>.sock` and exits; the running one is raised. It also holds the window helpers `place` (saved size, position, maximized; position is ignored on Wayland), `normal_geometry` and `activate_when_mapped` (make the new window active). Identical in every Fast app (this is the master): change it here and copy it to the others
crates/core/src/files.rs  private (0700/0600) atomic writes and `read_or_backup` (a bad file is kept as `<name>.bad.<time>`, never over an older backup). Identical in every Fast app (this is the master): change it here and copy it to the others
packaging/                .desktop, SVG icon, 256px PNG icon (the AppImage .DirIcon), metainfo (AppImage, Flatpak and CI validation)
appimage/build.sh         AppImage + .zsync (host libs, not bundled); CI: appimage.yml
flatpak/                  manifest, build.sh (vendors crates, builds outside the repo: `~/.cache/fasthello-flatpak`), new-signing-key.sh, signing-key.b64 (public half, after you run it); CI: flatpak.yml
docs/                     landing page (`site/index.html`, deployed with the Flatpak remote), `screenshots/`, FLATPAK-SIGNING.md, FLATHUB.md, ICON-STYLE.md and UI-STYLE.md (the shared icon and window rules of the Fast apps; the UI values live in `crates/app/ui/family.slint`, and the About card and Preferences row in `about.slint`; both are copied verbatim into every app, together with `controls.slint` (`TabBar`, `TabItem`, `MenuButton`, `CloseButton`, `StepButton`, `PlusIcon`, `AlertIcon`, `Icon`, `NeutralBadge`, `FilterBar`, `SearchBox`; the Widgets page shows the last four), `divider.slint` (`Divider`, a draggable pane separator: arrows resize, Return or double-click resets; put it inside the window's key `FocusScope`), and the shared icons in `ui/icons/`, of which each app keeps only those it uses)
README.md, BUILD.md       what users read / build, settings and details (keep both in step with behaviour)
dev/gen_po.py             writes the .po files from one table
scripts/ui-snapshot.sh    renders pages on a private Xvfb with canned data (crates/app/src/fixtures.rs, debug builds only, env FASTHELLO_FIXTURES=empty|single|many, FASTHELLO_PAGE=<n>, or <n>.<tab> for a tab of the Widgets page, or `settings` / `about` for the dialogs) to target/ui-snapshots/
```

## Commands

```bash
cargo build --profile fast    # iteration build, no LTO
cargo build --release         # thin LTO
cargo test                    # unit tests
```

System deps: `libfontconfig-dev libxkbcommon-dev libxkbcommon-x11-dev libx11-dev libxcb1-dev`. No GL/Skia/femtovg.

## Code conventions: Editing code

- Use the Edit tool for code changes. Don't splice files with sed, awk, python or heredocs through Bash.
- After editing Rust, run `cargo fmt && cargo clippy -- -D warnings && cargo test`. Re-read the surrounding block to confirm no braces, lines or whole components (e.g. pages) were deleted.
- After changing dependencies (`Cargo.toml` or `Cargo.lock`), also run `cargo audit`: CI runs it and fails on known vulnerabilities (warnings such as "unmaintained" do not fail). Fix with `cargo update -p <crate>`.
- After any change, also run `cargo build --profile fast` so the binary is built and cached for the owner's manual testing.

## Architecture decisions (inherited from FastMoji, measured there)

- **Software renderer only** (`winit` + `software`, forced in `main.rs` and in `Cargo.toml` features with `default-features = false`): ~27 MB RSS versus ~108 MB with the GL renderer.
- No async runtime. Scans/work in threads, results handed to the UI thread with `slint::invoke_from_event_loop`.
- Never hold a `RefCell` borrow while calling something that makes Slint re-read a model.
- Keep dependencies few and light.
- Slint notes: a `VerticalLayout` inside a `ScrollView` needs `alignment: start`, or a short list spreads its rows over the window; read-only `TextInput` (one per block) makes text selectable; use `content-y` (not `viewport-y`); a callback named `close` shadows a builtin (use `dismiss`); `FocusScope.capture-key-pressed` intercepts keys before `LineEdit`; a wrapped read-only `TextInput` in a nested layout reports one line of height, so give it room with `min-height`, estimated from the available width (a fixed character count leaves a blank band under lines that still fit on one line); `Text` and `TextInput` have no `padding`, so put the space in the parent layout's `spacing` or `padding`.

- A size computed from `root.width` and used inside the layout that sizes the window (the sidebar's maximum) is a binding loop: give that layout `x: 0px` and set the Window's `min-width` / `min-height` yourself. It shows only as a build *warning*, so don't build with `-q` or filtered output after `.slint` changes. The 424px kept for the page in `main.slint` is the Widgets page in pt_BR: raise it if a tab or translation gets wider, since nothing checks it.

## Look

- Native Fluent widgets on purpose: apps follow the system accent and light/dark mode. In Slint 1.19 the `Palette` colours are read-only; only `Palette.color-scheme` can be set (the Appearance setting does that). To change a colour you would have to write your own component.
- The Widgets page is the kit's `TabBar` of `TabItem`s over five stacked pages that are only hidden with `visible`, not Fluent's `TabWidget` (`ui/widgets.slint`, one component per tab inside a `ScrollView`). A `.po` context is the component name: `InputsTab`, `ListTab`, `TableTab`, `FeedbackTab`, `ButtonsTab`, `WidgetsPage`, `Main`, `SettingsDialog`, `About`.
- Tabs, in order (the number is the `<tab>` of `FASTHELLO_PAGE=1.<tab>`): 0 Inputs, 1 List, 2 Table, 3 Feedback, 4 Buttons. The Table tab's rows are searched, filtered and sorted in Rust (`FileTable` in `main.rs`: one place keeps the sort, query and filters, so they compose); the tab only holds the controls and calls `filter-changed` / `sort-files`. The `many` fixture opens its Filters panel.
- Ctrl+Tab / Ctrl+Shift+Tab change the Widgets tab (the first branch of `type-to-search` in `main.slint`; Shift+Tab arrives as `Key.Backtab`, and `widgets-tab-count` must equal the number of tabs in `widgets.slint`). It is off while Settings or About is open. Verified with `xdotool key ctrl+Tab`. Note `cargo clippy` does not relink `target/debug/fasthello`: run `cargo build` before testing keys.
- Type-to-search: `Main` wraps the page in a `FocusScope` (`main-keys`). Its `capture-key-pressed` sees every key before the focused widget, but only when focus is inside it, so `Main` calls `main-keys.focus()` at start-up and after the Settings dialog closes. On the Table tab a printable key (`is_printable` in `main.rs`: not space, control or arrow codes; no Ctrl/Alt/Meta) is appended to the search text and the search box is focused (`focus-search` counter, caret moved to the end). It steps aside when the search box already has focus (`search-focused`, otherwise it would swallow the key), except for Esc, which empties a non-empty search (the same function handles it, so no `FocusScope` is wrapped around the `LineEdit`). Verify with real keys on a private Xvfb (`xdotool key/type`, no coordinates), not only snapshots.
- Snapshots are 600x450 and cannot scroll, so a tab taller than that is only partly visible. To see all of it, render with a taller window: put `height = 900` in a `settings.toml` under a scratch `XDG_DATA_HOME` and run the script with that variable set.
- `LANGUAGE` (often `en_US` on a dev machine) beats `LANG`: to check a translation run the script with `LC_ALL=pt_BR.UTF-8 LANGUAGE=`.

## Dialogs

- Dialogs are in-window overlays (the last children of `Main`), not second windows: closing Main always ends the app and `scripts/ui-snapshot.sh` can capture them (`FASTHELLO_PAGE=settings|about`). They share one shell, `component Dialog` (dim background, Esc, Tab trap, card capped to the window height); a new dialog inherits it and puts its content inside. `SettingsDialog` (burger button in the sidebar header) holds Appearance and Language plus an About button; `About` opens from it and closing About returns to Settings (re-creating Settings gives its keys focus back, so Esc keeps working). The About version comes from `CARGO_PKG_VERSION`, the Website button opens `CARGO_PKG_REPOSITORY` with `xdg-open`. A `ScrollView` does not report its content's height, hence the explicit `preferred-height` in the settings card.
- Theme and language are saved the moment they change (`theme-changed` / `language-changed`, skipped when the value equals the stored one so start-up never writes); window size only on a normal exit. An unknown locale falls back to the English source strings (`select_language` in `main.rs`).

## Translations

- UI strings use `@tr()`; strings built in Rust go through the `Tr` global in `ui/main.slint`. Never `format!` user-visible text in Rust.
- `.po` files are generated by `dev/gen_po.py` (edit its table, run it, commit both). Slint's gettext context is the component name (`Main`, `Tr`). A new `@tr` string needs an entry in every language. A string with a count needs its own singular string for `n == 1` ("1 connection", not "1 connections"), with its own entry.
- Language = `settings.language` (`""` = system locale).
- Appearance = `settings.theme` (`""` = follow the system, `"light"`, `"dark"`). The Appearance box sets `Palette.color-scheme` in the `.slint` (`unknown` hands it back to the desktop). `THEMES` and `theme_index` in `crates/app/src/main.rs` keep the order of that list, and a test checks they agree. `Family.dark` reads the drawn background, so it stays right in every state.

## Conventions

- Rust 2024, `rustfmt` max_width 120, clippy `-D warnings`. Comments explain *why*, not what.
- Settings are serde TOML with `#[serde(default)]`; add a unit test for each new option so old files keep loading.
- Settings path: `$XDG_DATA_HOME/FastHello/settings.toml`.
- Update `README.md` when behaviour changes, and this file when you learn something non-obvious.

## Testing

- `cargo test`. Manual harnesses (if any) go in `dev/`, must never capture the whole screen, and must never click or type at hard-coded coordinates.
- Never `pkill -f` with a pattern that appears in your own command line; kill by PID.

### Verifying UI changes

- After any Slint UI change, run `scripts/ui-snapshot.sh <page>` and read the PNGs (empty, single, many) before saying the change is done. It uses a private Xvfb and canned data, so it never reads or changes the real system.
- Specifically check: rows don't stretch when a list has 1 item, badges and buttons are right-aligned, icons are sharp, items with no icon get a placeholder so headers stay aligned, vertical gaps between rows of one kind are even, counts read right at 1 ("1 items"), a name already in a header is not repeated in every row under it, text is selectable as a block, and empty or error states (e.g. "nothing found") don't throw errors.
- Controls in a row are the same height (32 px); tabs, search boxes and dialog cards use the kit's components (`TabBar`, `SearchBox`, the card in `docs/UI-STYLE.md`).
- If you can't launch it (e.g. the flow needs pkexec or a live X11 session), say so explicitly and list what I should test manually.

## GitHub flow and releases

Work on branches, PRs to `master`. CI: `ci.yml` (fmt, clippy, tests, MSRV, metainfo/desktop validation), `appimage.yml` (AppImage on every push/PR; on a `v*` tag it attaches to the release), `flatpak.yml` (bundle on every push/PR; on a `v*` tag it also publishes the signed remote and the landing page to GitHub Pages, then attaches the bundle), `virustotal.yml` (scans the AppImage and the Flatpak after their workflows; needs the `VIRUSTOTAL_API_KEY` secret). `RELEASING.md` has the one-time setup and the steps. Never commit or push on the owner's behalf.

Release gotchas (each one broke a first release):

- Bump the version in `Cargo.toml`, then run `cargo check` and commit `Cargo.lock`: CI uses `--locked`, so a stale lock fails every job.
- The metainfo needs a `<release version="X">` for the tag, or `flatpak.yml` fails.
- `appimagetool` builds `.DirIcon` from a PNG at the AppDir root, not from the SVG. The icon must follow `docs/ICON-STYLE.md` (the same tile shape for every Fast app, flat colors only). Regenerate `packaging/io.github.evandro777.FastHello.png` when the SVG changes: `convert -background none -density 384 packaging/io.github.evandro777.FastHello.svg -resize 256x256 packaging/io.github.evandro777.FastHello.png`.
- The first tag needs the one-time setup in `RELEASING.md`: the signing key and its secret, Pages, and the `v*` tag rule on the `github-pages` environment.

## Flatpak

App id `io.github.evandro777.FastHello`; `flatpak/build.sh --devel` installs `...FastHello.Devel` next to a release. Needs `flatpak-builder` and `org.freedesktop.Sdk//26.08` + `org.freedesktop.Sdk.Extension.rust-stable//26.08`. The runtime version `26.08` appears in five places (the manifest, the container image tag, the rust-stable install and its `GITHUB_PATH` line in `flatpak.yml`, and the header of `flatpak/build.sh`): bump them together.

- Auto-update = our own signed OSTree remote on GitHub Pages (`flatpak.yml`: `bundle` → `pages` → `release`), deployed on `v*` tags only. Every deploy replaces the whole site, so never deploy Pages from another trigger. The public key is `flatpak/signing-key.b64` (base64 of the binary export, made by `flatpak/new-signing-key.sh`; the template ships none); the private half is the secret `FLATPAK_GPG_PRIVATE_KEY`. See `docs/FLATPAK-SIGNING.md`.
- Keep `finish-args` minimal (the manifest says how for X11-only apps and trays). The build vendors crates (`cargo vendor`), so `flatpak/vendor` must not be in the manifest's `skip:`.
- Patterns to copy when an app needs them (FastClipboard has each one working): inside the sandbox `FLATPAK_ID` is set. A single-instance Unix socket must live in `$XDG_RUNTIME_DIR/app/$FLATPAK_ID/`, the only directory shared between `flatpak run`s. A ksni tray needs `.disable_dbus_name(true)` there. Start at login must go through the Background portal (`org.freedesktop.portal.Background.RequestBackground`, blocking, so from a thread), not a file in `~/.config`. A host command (for example `tesseract`) is reachable only through `flatpak-spawn --host`, which needs the user's own opt-in `flatpak override --talk-name=org.freedesktop.Flatpak`: never put that in the manifest.
- Resize pointers in the Flatpak need both halves, or the plain arrow shows: the manifest's `~/.icons` / `xdg-data/icons` / `XCURSOR_PATH` lines, and `flatpak_cursor_theme()` in `main.rs` (the host's `icons/default` symlinks into `/etc`, which the sandbox cannot follow, so the theme name is read from the settings portal).
- **Flathub policy:** manifests must NOT contain AI-generated content and AI must not open the submission PR. Do not write a Flathub manifest or submission text for the owner; `docs/FLATHUB.md` explains the process.

## Open items

- Screenshots for the README, the metainfo and the landing page come from `scripts/docs-screenshots.sh` (`docs/screenshots/<page>-light|dark.png`): re-run it after a visible UI change and commit the PNGs.
- Not tested with real keys yet: the Buttons tab's delete confirmation (Tab to the button, Return).

