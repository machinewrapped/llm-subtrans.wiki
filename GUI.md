# GUI-Subtrans

The most effective and efficient way to use GPT-Subtrans is with the GUI. Once installed (see readme) opening the GUI should just be a question of running the `gui-subtrans` command or shell script, depending on your platform.

## Main Window
![GUI v0 1 Main Window](https://user-images.githubusercontent.com/10140676/232313072-bb92020b-f5a8-4eeb-a919-6ef4c1c23a59.png)

### Toolbar
The main toolbar has only a few options at the moment:

1. **Load** - this will open a dialog where you can select an SRT file to translate, or a `.subtrans` project that was previously created from an SRT. A new project is created automatically if the `subtrans` file does not exist.

2. **Save** - the project file and translated subtitles are updated automatically after most operations, but if there is a need to save manually you can do it with this. Holding shift will open a dialog to select a different filename for the project.

3. **Quit** - bye bye.

### Project View
Once a project has been opened or created the central portion of the window will be populated with the views and tools that enable translation.

#### Project Toolbar
Currently only one button, which hides or shows the project options.

#### Project Options
When a new project is opened an options panel is automatically displayed prompting for information about the project. It's recommended to at least fill in the name of the movie and the target language. Adding further information like a synopsis and character list is of debatable value, but can sometimes help ChatGPT translate correctly.

The substitution list can be used to force words in either the source or the translation to be replaced. The expected format is a list of `replace this##with that` pairs.

There is a button at the bottom to open a separate window for GPT settings, which can safely be ignored for most users.

#### Scenes and Batches
The next column shows a list of scenes and batches, sorted as a tree. Selecting a scene will automatically expand it to show the batches, and display the subtitles and translations for that scene in the remaining columns.

Subtitles are automatically batched when an SRT file is loaded. One of the main reasons for developing the GUI was to allow more user control over the batches, though it is currently quite limited.

#### Subtitles view
The left panel shows the original lines from the scene. Selecting a subtitle will automatically highlight the matching translation, if there is one.

#### Selection view
Hidden at the bottom of the view is the Selection panel, which is actually where the most useful functionality can be found - most notably the **Translate Selection** button, which is what allows the GUI to actually do any translation.

Selected batches or scenes can also be merged here, creating larger batches or scenes. 

**Coming soon:** splitting scenes and batches, and merging or splitting individual lines.

### Log Window
Various updates about completed or ongoing operations will be displayed here, colour coded for INFO/WARNING/ERROR messages (or the extremely verbose DEBUG, if enabled).

### Status Bar
Brief messages regarding the app's most recent activity.
