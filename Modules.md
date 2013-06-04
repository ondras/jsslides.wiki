# Available modules in V3

To register new module, add `Slides.modules.YOURMODULE = YOURCONFIG;` to your HTML document. To deactivate a default module, add `delete Slides.module.MODULENAME;`.

### Keyboard control
* Implements keyboard-based navigation (arrows, PageUp/Down, Space, Backspace, Home/End)
* Default configuration: `Slides.modules.keyboard = true;`

### URL
* Persists current slide number to the URL; implements browser history and permalinks
* Default configuration: `Slides.modules.url = true;`

### Title
* Creates and updates browser window title
* Default configuration: `Slides.modules.title = "(%n) %t";`
* Available template replacements:
  * `%t` = Presentation title
  * `%s` = Current slide's title
  * `%n` = Current slide's number
  * `%c` = Total slide count

