# Flowery.WinUI.Kanban

A native Kanban board for WinUI 3 on Windows, themed by [Flowery.WinUI](https://www.nuget.org/packages/Flowery.WinUI).

- Several boards with a home screen, search and sorting
- Columns with WIP limits, swimlanes and drag and drop
- JSON persistence with schema migration, or your own store through `IBoardStore`
- Undo and redo, filtering, metrics and keyboard support
- Tap to open and hold to drag with touch or pen
- Twelve UI languages with runtime switching

## Requirements

- A WinUI 3 app on .NET 10 for Windows (`net10.0-windows10.0.19041` or later)
- Windows 10 version 2004 (build 19041) or later

## Get started

1. Add the package. It brings `Flowery.WinUI` with it.

   ```powershell
   dotnet add package Flowery.WinUI.Kanban
   ```

2. Merge the core resources and then the Kanban resources, both after `XamlControlsResources`, in `App.xaml`.

   ```xml
   <ResourceDictionary>
       <ResourceDictionary.MergedDictionaries>
           <XamlControlsResources xmlns="using:Microsoft.UI.Xaml.Controls" />
           <ResourceDictionary Source="ms-appx:///Flowery.WinUI/Themes/Generic.xaml" />
           <ResourceDictionary Source="ms-appx:///Flowery.WinUI.Kanban/Themes/Generic.xaml" />
       </ResourceDictionary.MergedDictionaries>
   </ResourceDictionary>
   ```

3. Place the board on a page.

   ```xml
   xmlns:kanban="using:Flowery.WinUI.Kanban.Controls"

   <kanban:FlowKanban x:Name="ProjectBoard" />
   ```

## Fill a board from code

`FlowKanbanManager` works on the board of a control:

```csharp
using Flowery.WinUI.Kanban.Controls;

var manager = new FlowKanbanManager(ProjectBoard);
var backlog = manager.AddColumn("Backlog");
manager.AddTask(backlog, "Write the release notes", "For the next version");
```

## Assignees

The app supplies the people a task can be assigned to. The package does no sign-in and talks to no account service.

```csharp
ProjectBoard.AssigneeAdapter = new FlowKanbanAssigneeAdapter(new[]
{
    new FlowKanbanAssignee("person-42", "Mina Singh")
});
```

Keep the ID of a person the same between app sessions, because the board stores it with each task.

## More

- [Kanban documentation](https://github.com/tobitege/Flowery.WinUI/blob/main/llms-static/FlowKanban.md)
- [Changelog](https://github.com/tobitege/Flowery.WinUI/blob/main/CHANGELOG.md)
- [Gallery app with a live board](https://github.com/tobitege/Flowery.WinUI/releases)
- [Source and issues](https://github.com/tobitege/Flowery.WinUI)

License: [MIT](https://github.com/tobitege/Flowery.WinUI/blob/main/LICENSE)
