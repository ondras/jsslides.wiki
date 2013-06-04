# Available modules in V3

To register new module, add `Slides.modules.YOURMODULE = YOURCONFIG;` to your HTML document. To deactivate a default module, add `delete Slides.module.MODULENAME;`.

### Keyboard control
* Implements keyboard-based navigation (arrows, PageUp/Down, Space, Backspace, Home/End)
* Default configuration:
```js
Slides.modules.keyboard = true;
```

### URL
* Persists current slide number to the URL; implements browser history and permalinks
* Default configuration: 
```js
Slides.modules.url = true;
```

### Title
* Creates and updates browser window title
* Default configuration:
```js
Slides.modules.title = "(%n) %t";
```
* Available template replacements:
  * `%t` = Presentation title
  * `%s` = Current slide's title
  * `%n` = Current slide's number
  * `%c` = Total slide count

### Progress
* Maintains an element with progress information and adjust its width
* Progress node will be appended to a parent node specified by a CSS selector
* Default configuration:
```js
Slides.modules.progress = {
  template: "%n/%c",
  parent: "footer"
};
```

### Time
* Maintains an element and adjust its width based on an expected presentation duration
* Time node will be appended to a parent node specified by a CSS selector
* Default configuration:
```js
Slides.modules.time = {
  length: 10*60*1000,
  parent: "footer"
};
```

### Skin
* Applies a stylesheet
* Default configuration:
```js
Slides.modules.skin = "default";
```

### Language
* Toggles content with respect to a currently selected language
* Shows/hides elements with `lang=xx` attribute
* Default configuration:
```js
Slides.modules.language = ["en"];
```

### Transition
* Uses animated transition effect when switching slides
* Default configuration:
```js
Slides.modules.transition = "horizontal";
```
* Available transitions: `none vertical horizontal blend corner`
