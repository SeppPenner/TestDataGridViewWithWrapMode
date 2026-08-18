# Project rules for Claude

## What this is

TestDataGridViewWithWrapMode is a single Windows Forms application written in **Visual Basic**. It
exists to try out how a `DataGridView` behaves when `WrapMode` is on: you type multi line text into
a `RichTextBox`, the program measures every line and the whole text, and writes the result into a
grid whose cells wrap. It is a scratch program, not a library: nothing here is published as a NuGet
package, there is no installer, no setup project and no CI file in the repository.

One solution `src/TestDataGridViewWithWrapMode.sln` with exactly one project:

- `src/TestDataGridViewWithWrapMode/TestDataGridViewWithWrapMode.vbproj`, `OutputType` `WinExe`,
  `UseWindowsForms`, `StartupObject` `TestDataGridViewWithWrapMode.Main`.

Files inside `src/TestDataGridViewWithWrapMode`:

- `Main.vb`: the whole logic, three event handlers and nothing else.
  - `Form1_Load` creates the columns: one column `Test` in `DataGridView1`, the two columns `Wert`
    and `Warnung` in `DataGridView2`, all with `AutoSizeMode` `AllCells` and `WrapMode` `True`.
  - `RichTextBox1_TextChanged` refills `DataGridView2` on every keystroke: one row per line with its
    length, plus the text `Zeile zu lang!` in the second column when a line is longer than 50
    characters. `TextBox1` gets the total length, `TextBox2` a warning when the total passes 255.
  - `Button1_Click` joins the lines with `Environment.NewLine` and adds the result as one row to
    `DataGridView1`, then calls `AutoResizeRows` and `AutoResizeColumns`. A line longer than 50
    characters aborts with a message box, a total longer than 255 characters is refused as well.
- `Main.Designer.vb` and `Main.resx`: designer generated, edit them through the Windows Forms
  designer, not by hand. The comments in the designer file are German because Visual Studio wrote
  them.
- `GlobalUsings.vb`: exists, but is empty (0 bytes), see the quirks below.
- `Arrow.ico`: the application icon. `License.txt`: copied to the output directory on every build.

Repository root: `README.md` (badges and a single sentence of description), `Changelog.md`,
`License.txt` (MIT), `Arrow.ico`, `.gitignore`, `.gitattributes` and `src/.editorconfig`. There is
no `Updating.md`, no `HowToUse.md`, no test project, no `.github` folder and no
`Directory.Build.props`.

## Build

```powershell
dotnet build src/TestDataGridViewWithWrapMode.sln -c Release
```

There are no tests, so there is no `dotnet test`. A behaviour change is verified by starting the
program and typing into the `RichTextBox`.

- Single target framework `net10.0-windows`, no multi-targeting. `RuntimeIdentifiers` is `win-x64`,
  but nothing in the repository builds RID specific, and the publish is framework dependent.
- All build properties live directly in the single `.vbproj`. There is **no**
  `Directory.Build.props` in this repository.
- `TreatWarningsAsErrors` is enabled, so every warning breaks the build, NuGet warnings (`NU****`)
  from restore included. A clean build reports zero warnings, keep it that way.
- `NU1803` (HTTP source usage during restore) is the one warning suppressed via `NoWarn`. Fix
  warnings instead of extending that list. `NuGetAudit` and `NuGetAuditMode=all` are on, so a
  vulnerable transitive package fails the build too.
- The only package reference is `GitVersion.MsBuild`, and versions come from it out of the git tags,
  for example `1.0.9-1` for the first commit after tag `1.0.8`. Never edit a version property or an
  assembly version by hand.
- Restore needs nuget.org. If a private feed is configured globally on the machine and answers 404
  for public packages, restore fails with `NU1301`. Then build with an explicit source:
  `dotnet build src/TestDataGridViewWithWrapMode.sln --source https://api.nuget.org/v3/index.json`.

## Code conventions

Follow the surrounding code:

- Visual Basic, `Option Strict` and `Option Explicit` are not set in the project file, so the
  compiler defaults apply (`Option Strict Off`). The existing code relies on that, for example
  `Dim result = ""` and `If Not result = Nothing Then`.
- The designer file qualifies every member with `Me.`, `Main.vb` does not. Both stay as they are.
- Event handlers are wired with `Handles`, not with `AddHandler`.
- No XML doc comments anywhere in this repository, and no file header comment blocks. Do not start
  adding them to single files, that would make the code less consistent, not more.
- `src/.editorconfig` sets CRLF, four spaces, UTF-8 and sorts `System` usings first, see the quirks
  for the part of it that does nothing here.

## Known quirks

Do not silently "clean up" these, they are existing behaviour:

- **`GlobalUsings.vb` is empty.** The file is tracked with 0 bytes, and the changelog entry for
  version 1.0.4.0 claims global usings were added. Deleting it would change nothing. The imports the
  code actually gets come from `ImplicitUsings`, which for a VB project means `Microsoft.VisualBasic`,
  `System`, `System.Collections`, `System.Collections.Generic`, `System.Diagnostics`, `System.Linq`,
  `System.Xml.Linq` and `System.Threading.Tasks` (check with
  `dotnet msbuild src/TestDataGridViewWithWrapMode/TestDataGridViewWithWrapMode.vbproj -getItem:Import`).
  `System.Windows.Forms` is **not** among them, which is why `Main.vb` imports it explicitly and the
  designer writes fully qualified type names.
- **`Nullable` is enabled and does nothing.** Nullable reference types are a C# feature. The property
  sits in the `.vbproj` because the file was copied from the sibling C# repositories.
- **`src/.editorconfig` is a C# file.** Every `csharp_*` rule and the whole `[*.cs]` section have no
  effect here. What is left over for VB are `end_of_line`, `indent_style`, `indent_size`, `charset`,
  `dotnet_sort_system_directives_first`, `dotnet_style_qualification_*` and `IDE0005`. Those are IDE
  rules and `EnforceCodeStyleInBuild` is not set, so they only show up in Visual Studio and never
  break the build, in spite of `TreatWarningsAsErrors`.
- **`GoTo out`.** `Button1_Click` leaves the loop with `GoTo out` to a label `out:` at the very end
  of the method. `Exit For` plus a flag or `Exit Sub` would do the same, but the jump is the existing
  shape of that method.
- **`Form1_Load` handles `MyBase.Load` of a form called `Main`.** The form was renamed at some point,
  the handler was not. Renaming it now is a pure cosmetic change with a designer round trip attached.
- **German texts in an English repository.** Every user visible string (`Zeile x ist zu lange`,
  `Gesamtnachricht ist länger als 255 Zeichen`, `Maximale Länge von 255 überschritten`, the labels in
  the designer) is hardcoded German, while README, changelog and commit messages are English. There
  is no resource file and no language switch.
- **The limits 50 and 255 are hardcoded twice.** Both `RichTextBox1_TextChanged` and `Button1_Click`
  carry their own copies of the two numbers. Change one place and the grid disagrees with the button.
- **`Timer1` is dead.** The designer creates it and declares it `WithEvents`, no code ever starts it
  or handles its `Tick`.
- **`Arrow.ico` and `License.txt` exist twice**, once in the repository root and once in the project
  folder. The project folder copies are the ones the build uses (`ApplicationIcon` and
  `CopyToOutputDirectory=Always`).
- **String concatenation uses `+`, not `&`.** With `Option Strict Off` that is a trap in general, but
  every operand at the call sites is already a `String`, so it behaves like a concatenation. Leave it
  unless the surrounding line is being rewritten anyway.
- **AppVeyor badge without CI in the repository.** `README.md` links an AppVeyor build that is
  configured outside of this repository. There is no pipeline file here.
- **`.gitattributes` is the unmodified Visual Studio template** with `* text=auto` and every other
  rule commented out. Any binary file that must not be normalized needs its own rule.
- **Stale `bin` and `obj` folders.** The working tree still holds the output of every framework this
  program ever targeted, starting at `net5.0-windows7.0`. They are ignored by `.gitignore`, so they
  only clutter a `grep`.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.9.0 (YYYY-MM-DD)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.8`, `1.0.7`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

The version in the `Changelog.md` has four parts (`1.0.9.0`), the tag has three (`1.0.9`). GitVersion
turns the tag into the assembly version, so an untagged commit produces something like
`1.0.9-1+Branch.master.Sha...`. There is no installer to build and no package to push, so the release
ends with the push.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release versions come from tags on exact commits, an amended commit leaves its tag pointing at a
  commit that no longer exists in the branch.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project files such as `.vbproj` are **always English**, regardless
  of the language used in the conversation. The German strings listed under the quirks are user
  visible texts and stay German.
- **No em dashes or en dashes** (`—`, `–`), neither in prose, commit messages, code comments nor
  documentation. Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
