# GUI-Subtrans

The most effective and efficient way to use GPT-Subtrans is with the GUI. Once installed (see readme) opening the GUI should just be a question of running the `gui-subtrans` command or shell script, depending on your platform.

## Main Window
![GUI v0 1 9 Main Window with options](https://github.com/machinewrapped/gpt-subtrans/assets/10140676/faf4204d-9566-4753-83ae-14730cde644e)

### Toolbar
The main toolbar provides access to the basic functionality, which is all that's required for the most straightforward use cases:

1. **Load** - this will open a dialog where you can select an SRT file to translate, or a `.subtrans` project that was previously created from an SRT. A new project is created automatically if the `subtrans` file does not exist.

2. **Save** - the project file and translated subtitles are updated automatically after most operations, but if there is a need to save manually you can do it with this. Holding shift will open a dialog to select a different filename for the project. Translated subtitles are always saved in the same directory as the project, with a -ChatGPT suffix on the filename.

3. **Start** - this will start or resume translating subtitles, processing one batch at a time until the translation is complete. When resuming translation any batches that have errors will be retried.

4. **Fast Forward** - will start or resume translating on multiple threads. This can greatly improve the translation speed, but is less stable so it should only be treated as a preview feature.

5. **Stop** - only enabled when a translation is running, this will terminate the running jobs. It waits for the current command to complete, which can take a while.

6. **Settings** - check or update various settings and options for the application, e.g. for communicating with the GPT service.

7. **Quit** - bye bye.

### Project View
![GUI v0 1 6 Main Window](https://user-images.githubusercontent.com/10140676/235349503-3485c2fe-9d55-474a-92c1-5db9df7aa158.png)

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

Scenes and batches that have not been translated have a darker header colour, whilst scenes or batches that had an unrecovered error during translation will be highlighted in red.

Double-clicking a scene or batch brings up a dialog where the summary can be set or edited. An accurate summary can greatly improve the quality of GPT's (re)translation, which feeds forward to subsequent scenes and batches.

![GUI v0 2 1 Batch Editor](https://github.com/machinewrapped/gpt-subtrans/assets/10140676/abc25062-409d-45d5-a16e-5f85c3f6917c)

#### Subtitles view
The left panel shows the original lines from the scene. Selecting a subtitle will automatically highlight the matching translation, if there is one.

Double-clicking a subtitle (either original or translated) will bring up an editor where both the original and translated line can be edited.

#### Selection view
Some of the most useful functionality is hidden at the bottom the subtitle view, with a number of options that are dynamically shown depending on the current selection. It's also the most experimental and unreliable functionality, so handle with care.

Individual scenes or batches can be translated, batches or scenes can be merged, creating larger batches or scenes. Individual lines can be merged, which can be helpful when ChatGPT insists on merging them in the translation, desynchronising subsequent lines.

**Coming soon:** splitting scenes and batches.

### Log Window
Various updates about completed or ongoing operations will be displayed here, colour coded for INFO/WARNING/ERROR messages (or the extremely verbose DEBUG, if enabled).

### Status Bar
Brief messages regarding the app's most recent activity.

### Settings Dialog
![GUIOptions v0 1 9](https://github.com/machinewrapped/gpt-subtrans/assets/10140676/bfa68aee-34e9-4ff3-a535-20075f9bc77e)

Settings are grouped into 4 sections: basic application-wide settings, settings for communicating with the OpenAI service, options relating to how translations are managed, and some more "expert" settings for tweaking various aspects of the program behaviour.

Consult the [README](https://github.com/machinewrapped/gpt-subtrans#advanced-usage) for more information about the settings. 