# Agent notes

Windows-only WPF app (`net8.0-windows`, project `FileBrowser`). It can't be built or run on macOS/Linux and there is no `dotnet` SDK here, so verify changes by careful reading. On Windows: `dotnet build FileBrowser.csproj`, `dotnet run --project FileBrowser.csproj`, or open `FileBrowser.sln` in Visual Studio. There is no test project or lint config.

## Conventions

- `Nullable` and `ImplicitUsings` are disabled in the csproj. Don't add nullable annotations or rely on implicit usings; keep explicit `using` blocks per file.
- No DI container and no third-party MVVM toolkit. Services are built by hand in `App.xaml.cs` (`OnStartup`) and passed to `MainViewModel`. Commands use the primitives in `Mvvm/`.
- OS-facing code (file I/O, clipboard, process launch, P/Invoke) stays in `Services/` behind an interface. View models must not touch `System.IO`, `System.Windows.Clipboard` or `Process` directly.
- Slow file operations (enumeration, copy, move, delete) stay `async` and take a `CancellationToken`.
- No business logic in code-behind. Only view glue lives there.

## Gotchas

- Delete goes through `Microsoft.VisualBasic.FileIO.FileSystem` for real Recycle Bin behavior.
- The clipboard service uses the real Windows clipboard (`CF_HDROP` plus "Preferred DropEffect") so it round-trips with Explorer.
- Directory loads in `MainViewModel` are superseded via a `CancellationTokenSource` per navigation, so a slow load can't overwrite a newer one.
- `FolderTreeItemViewModel` caches its in-flight child-load `Task` so a click and a programmatic sync-to-path never double-load.
- `FileSystemItemViewModel` is immutable; the listing is rebuilt wholesale on each load.
- All keyboard shortcuts live in one `Window_PreviewKeyDown` handler (not XAML `KeyBinding`s) so the "ignore keys while a `TextBox` has focus" guard applies to every shortcut.
- Multi-select is forwarded from `ListView.SelectedItems` to `MainViewModel.UpdateSelection(...)` in code-behind, since WPF can't bind it.
- Per-row `ContextMenu` commands bind through `PlacementTarget.Tag` (set in the `ListViewItem` style), because a `ContextMenu` doesn't inherit `DataContext`.
