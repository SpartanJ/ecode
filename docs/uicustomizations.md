## UI Customizations

### Custom editor color schemes

Custom editor color schemes can be added in the user color schemes directory found at:

* *Linux*: uses `XDG_CONFIG_HOME`, usually translates to `~/.config/ecode/editor/colorschemes`
* *macOS*: uses `Application Support` folder in `HOME`, usually translates to `~/Library/Application Support/ecode/editor/colorschemes`
* *Windows*: uses `APPDATA`, usually translates to `C:\Users\{username}\AppData\Roaming\ecode\editor\colorschemes`

Any file written in the directory will be treated as an editor color scheme file. Each file can contain
any number of color schemes.

#### Editor Color Scheme Keys Map

The following keys are valid for the default set of syntax highlighting options in ecode.

| Key                                   | Usage                                                                                                                             | Used for UI Colors when Syntax Color Scheme enabled                                                                                                          | fallback/default (when unspecified)  | syntax                                                                                                                                                                                             |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `background`                          | background color of editor area                                                                                                   | `--back`, `--tab-active`, `--term-back-color`                                                                                                                |                                      |                                                                                                                                                               |
| `widget_background`                   | background for panels and widgets that may spawn inside the editor                                                                | `--list-back`, `--menu-back`, `--menu-font-active`                                                                                                           | `gutter_background`                  |                                                                                                                                                               |
| `gutter_background`                   | background for gutter area (contains line numbers)                                                                                |                                                                                                                                                              | `background`                         |                                                                                                                                                               |
| `text`                                | text/code color for default visual text in the editor                                                                             | `--font`, `--term-font-color`, `--icon-line-hover`, `--menu-font`                                                                                            |                                      |                                                                                                                                                               |
| `caret`                               | caret color (blinking cursor)                                                                                                     |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `selection`                           | background color for selected text ranges                                                                                         | `--item-hover`, `--tab-hover`, `--icon-back-hover`                                                                                                           |                                      |                                                                                                                                                               |
| `line_highlight`                      | background color of code line where caret is (current line) and selected lines (bg outside of selection box/text)                 | `--button-back`, `--separator`, `--slider-button`, `--scrollbar-border`, `--tab-back`                                                                        |                                      |                                                                                                                                                               |
| `selection_region`                    | highlighted regions in batch operations such as find/replace                                                                      | `--scrollbar-hback-hover`                                                                                                                                    | `selection`                          |                                                                                                                                                               |
| `matching_bracket`                    | background highlighting of matchable operators such as bracket pairs or quotes                                                    |                                                                                                                                                              | `selection`                          |                                                                                                                                                               |
| `matching_selection`                  | selecting text will highlight the same string sequence reoccurring in the document. Background color for reoc. text.              |                                                                                                                                                              | `selection`                          |                                                                                                                                                               |
| `matching_search`                     | background color for highlighted search/find results                                                                              |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `line_number`                         | color of line numbers in the gutter (inactive)                                                                                    | `--button-border`, `--slider-back`, `--tab-line`, `--menu-border`                                                                                            |                                      |                                                                                                                                                               |
| `line_number2`                        | color of the active line number(s) (see `line_highlight`)                                                                         | `--font-hint`, `--slider-border`, `--tab-close`, `--tab-font-inactive`, `--icon-line`, `--menu-font-disabled`, `--floating-icon`, `--disabled-color`         |                                      |                                                                                                                                                               |
| `whitespace`                          | color of visual whitespace markers (if enabled)                                                                                   |                                                                                                                                                              | `selection`                          |                                                                                                                                                               |
| `line_break_column`                   | color of the line breaking column (code length marker)                                                                            | `--disabled-border`                                                                                                                                          | `selection`                          |                                                                                                                                                               |
| `suggestion`                          | color control for unselected suggestion items (autocomplete/lsp popup)                                                            |                                                                                                                                                              |                                      | `foreground,background`                                                                                                                                       |
| `suggestion_selected`                 | color control for selected suggestion items                                                                                       |                                                                                                                                                              |                                      | `foreground,background`                                                                                                                                       |
| `suggestion_scrollbar`                | scrollbar in suggestion box if list is large enough                                                                               | `--scrollbar-button`                                                                                                                                         | `line_highlight`                     |                                                                                                                                                               |
| `minimap_background`                  | background of the right code minimap area                                                                                         |                                                                                                                                                              | `background`                         | transparency suggested (e.g. `#282828AA`)                                                                                                                     |
| `minimap_visible_area`                | in the code minimap, there is a rectangle marking the currently visible section. background of said rectangle.                    | `droppable-hovering-color`                                                                                                                                   |                                      |                                                                                                                                                               |
| `minimap_current_line`                | the color of `line_highlight` on the minimap                                                                                      |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `minimap_hover`                       | the responsive color change when hovering mouse pointer over `minimap_visible_area`                                               |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `minimap_selection`                   | color of `selection` on the minimap                                                                                               | `--highlight-primary`                                                                                                                                        |                                      |                                                                                                                                                               |
| `minimap_highlight`                   | color of search/find highlights (`matching_search`) on the minimap                                                                |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `error`                               | color of message and wavy underline in error feedback (lsp, lint, ...)                                                            | `--tab-close-hover`, `--icon-back-alert`, `--theme-error`                                                                                                    |                                      |                                                                                                                                                               |
| `warning`                             | color of message and wavy underline in warnings                                                                                   | `--theme-warning`                                                                                                                                            |                                      |                                                                                                                                                               |
| `notice`                              | color of message in informative notices                                                                                           |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `normal`                              | all canonical text/default code in code files (identifiers, variables, ...)                                                       | `--icon`                                                                                                                                                     |                                      |                                                                                                                                                               |
| `symbol`                              | currently not used, most probably will be deprecated                                                                              |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `comment`                             | code comments; inline & multiline                                                                                                 |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `keyword`                             | language keywords (if, for, while, static, ...)                                                                                   |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `type`                                | type names                                                                                                                        | `--primary`, `--font-highlight`, `--tab-font-active`, `--icon-active`                                                                                        |                                      |                                                                                                                                                               |
| `parameter`                           | used in function parameter names                                                                                                  |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `number`                              | numeric value (1, 3.1415, 0x282828AA, ...)                                                                                        |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `literal`                             | boolean literals and special constants resembling a valuable meaning (True, Null, undefined, ...)                                 |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `string`                              | string literals (_"Goodbye, World!",_ ...)                                                                                        |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `operator`                            | mathematical, logical or language-agnostic operators (`+-*/=!=&&\|\|`)                                                            |                                                                                                                                                              |                                      |                                                                                                                                                               |
| `function`                            | the name of a function (often before `()` parentheses)                                                                            | `--theme-success`                                                                                                                                            |                                      |                                                                                                                                                               |
| `link`                                | color of a callable/clickable hyperlink                                                                                           |                                                                                                                                                              | `function`                           |                                                                                                                                                               |
| `link_hover`                          | colors and theming when hyperlink is hovered by mouse pointer                                                                     |                                                                                                                                                              | `function`                           | list color-code -> transparency -> shaded -> underlined (modifiers enabled with adding the respective keyword);  e.g. `#282828,transparent,shadow,underline`  |

Examples can be found [here](https://github.com/SpartanJ/eepp/blob/develop/bin/assets/colorschemes/colorschemes.conf).

#### Editor Color Scheme Operators/Valid values

Next to the colors, every highlighted object can be suited with an array of modifiers to change the appearance of the text or object. These are entered in a comma-separated list without spacing.

**Available modifiers are:**

- `bold`
- `italic`
- `underline`
   - alt. `underlined`
- `strikethrough`
- `shadow` (outline)
- `regular` (explicitly unstyled, default)
- `outline(<color>, <thickness>)`
   - e.g. `outline(#cccccc, 0.7)`

e.g. `link_hover = #4CE0BC,bold,underline,outline(#ffffff, 0.1)`

### Custom terminal color schemes

Custom terminal color schemes can be added in the user terminal color schemes directory found at:

* *Linux*: uses `XDG_CONFIG_HOME`, usually translates to `~/.config/ecode/terminal/colorschemes`
* *macOS*: uses `Application Support` folder in `HOME`, usually translates to `~/Library/Application Support/ecode/terminal/colorschemes`
* *Windows*: uses `APPDATA`, usually translates to `C:\Users\{username}\AppData\Roaming\ecode\terminal\colorschemes`

Any file written in the directory will be treated as a terminal color scheme file. Each file can contain
any number of color schemes.

The format of a color scheme can be read from [here](https://github.com/SpartanJ/eepp/blob/develop/bin/assets/colorschemes/terminalcolorschemes.conf).

### Custom UI themes

Custom UI schemes can be added in the user UI themes directory found at:

* *Linux*: uses `XDG_CONFIG_HOME`, usually translates to `~/.config/ecode/themes`
* *macOS*: uses `Application Support` folder in `HOME`, usually translates to `~/Library/Application Support/ecode/themes`
* *Windows*: uses `APPDATA`, usually translates to `C:\Users\{username}\AppData\Roaming\ecode\themes`

A custom UI theme file must have the extension `.css`, ecode will look for all the files with `.css`
extension in the directory, the UI theme name is the file name without the extension. The new theme
will appear in `Settings -> Appearance -> Theme & Language -> UI Theme`.

Custom UI themes allow customizing the editor at the user's will. Since ecode uses CSS to style all the
elements of the UI, creating new themes is quite easy. It's possible to customize only the color palette
but it's also possible to customize all the UI elements if desired. Customizing the whole UI theme can
be extensive, but customizing the colors is as simple as changing the values of the CSS variables used
to color the UI. For reference, the complete base UI theme used by ecode can be seen [here](https://github.com/SpartanJ/eepp/blob/develop/bin/assets/ui/breeze.css).
The most important selector would be the `:root` selector, where all the variables are defined. Color
variables can be easily extracted from that file.

A simple example of a custom UI theme that changes only the tint colors, let's call it `Breeze Light Red.css`:

```css
:root {
	--inherit-base-theme: true;
	--primary: #e93d66;
	--scrollbar-button: #a94074;
	--item-hover: #502834;
	--tab-hover: #5e3347;
}
```

That effectively would create/add a new UI theme with light red colors.
A very important detail is that if the UI theme must inherit the complete definition of the default theme,
we must add `--inherit-base-theme: true` to the `:root` element, otherwise the UI theme must be defined
completely, which means, every widget must be styled from scratch (not recommended given its complexity).
It's also possible to override the style of the different widgets redefining their properties with the
usual rules that apply to the well-known CSS specification (A.K.A. using adequate
[specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity) and probably abusing the
[!important](https://developer.mozilla.org/en-US/docs/Web/CSS/important) flag).

#### Declaring light or dark appearance

For a fixed light or dark palette, set `--color-scheme` on `:root`:

```css
:root {
	--inherit-base-theme: true;
	--color-scheme: dark;
	--back: #1a1b26;
	--font: #a9b1d6;
}
```

Accepted values are `light` and `dark`. While the theme is active, ecode uses this value for
`prefers-color-scheme` media queries and `light-dark()` values, so inherited widget styles match
the palette. The variable declares the palette's appearance; the theme still supplies its colors.

The user's saved **UI Prefers Color Scheme** setting remains unchanged. Switching to a theme
without `--color-scheme` restores that setting. Omit the variable when a theme should follow the
configured Light, Dark, or System preference, for example when it provides both palettes through
media queries.

### Customizing the User Interface with `style.css`

The `style.css` file is a powerful tool for customizing the user interface (UI) of ecode, allowing users to tailor the look and feel of the editor to their preferences. Inspired by Firefox's `userChrome.css`, this stylesheet enables you to override nearly all built-in UI style rules, providing extensive flexibility to personalize the editor's appearance. Whether you want to adjust colors, fonts, layouts, or other visual elements, `style.css` gives you fine-grained control over the UI.

#### CSS Engine in ecode

ecode's UI customization is powered by a custom CSS engine based on the eepp GUI framework, which closely aligns with the CSS3 specification. While it adheres to standard CSS3 conventions, the eepp CSS engine includes some unique properties and behaviors specific to ecode's rendering system. For a complete reference of supported properties, syntax, and eepp-specific extensions, consult the [eepp CSS specification](https://eepp.ensoft.dev/page_cssspecification.html).

This CSS3-based engine ensures compatibility with familiar CSS syntax, making it easy for users with web development experience to customize the UI. However, some eepp-specific rules may require additional learning for optimal use. The specification documentation provides detailed guidance on these extensions, including examples and best practices.

#### Location of `style.css`

By default, ecode looks for the `style.css` file in a platform-specific configuration directory. If the file does not exist, you can create it in the appropriate location to start customizing the UI. The default paths are:

- **Linux**: Uses the `XDG_CONFIG_HOME` environment variable, typically resolving to `~/.config/ecode/style.css`.
- **macOS**: Stored in the `Application Support` folder within the user's home directory, typically `~/Library/Application Support/ecode/style.css`.
- **Windows**: Located in the `APPDATA` directory, typically `C:\Users\{username}\AppData\Roaming\ecode\style.css`.

If you prefer to store `style.css` in a custom location, you can specify an alternative file path using the `--css` command-line parameter when launching ecode. For example:

```bash
ecode --css /path/to/custom/style.css
```

This flexibility allows you to maintain multiple stylesheets for different workflows or share them across systems.

#### How Customization Works

The `style.css` file operates similarly to Firefox's `userChrome.css`. It is loaded after ecode's default styles, meaning your custom rules take precedence and can override built-in styles for most UI elements. This includes, but is not limited to:

- **Editor components**: Customize the appearance of the code editor, such as background colors, font sizes, or line spacing.
- **UI elements**: Modify toolbars, menus, side panels, or status bars to match your preferred aesthetic or workflow.

To get started, create or edit the `style.css` file in the appropriate directory and add standard CSS3 rules. For example, to add some padding to the PopUpMenu buttons, you might add:

```css
PopUpMenu > *
{
	padding-top: 4dp;
	padding-bottom: 4dp;
}
```

For eepp-specific properties or advanced customization, refer to the [eepp CSS specification](https://eepp.ensoft.dev/page_cssspecification.html). Always test your changes to ensure compatibility, as some properties may behave differently due to ecode's custom rendering engine.

#### Tips for Effective Customization

- **Start small**: Begin with simple changes, such as adjusting colors or fonts, before tackling complex layout modifications.
- **Use the Inspect Widgets tool**: If you're familiar with web development, you can inspect ecode's UI elements using its built-in widget inspector tool to identify class names or IDs for targeting specific components. Inspector can be found at `Settings -> Tools -> Inspect Widgets` .
- **Backup your styles**: Save a copy of your `style.css` file before making significant changes to avoid losing your customizations.
- **Leverage the community**: Explore online forums or the ecode community for shared `style.css` examples to inspire your customizations.

#### Troubleshooting

If your custom styles are not applied as expected:

- Verify that the `style.css` file is in the correct directory or properly specified via the `--css` parameter.
- Check for syntax errors in your CSS, as invalid rules may prevent the stylesheet from loading correctly.
- Ensure that your selectors are specific enough to override ecode's default styles, as some built-in rules may have higher specificity. You can always rely on [!important](https://developer.mozilla.org/en-US/docs/Web/CSS/important) if needed.
- Consult the [eepp CSS specification](https://eepp.ensoft.dev/page_cssspecification.html) to confirm that your properties are supported by the eepp CSS engine.

By leveraging `style.css`, you can transform ecode's UI to suit your unique needs, creating a personalized and productive coding environment.

### GUI Color Schemes Spec Map

These are the variables of the base UI theme (`breeze.css`) with their dark-mode values; the light
mode overrides them with the same roles. A custom UI theme only needs to declare the ones it changes.

```css
:root {
	--primary: #3daee9; /* accent color: focus and hover borders, selections, links, checked boxes, progress bars and sliders */
	--back: #31363b; /* window background: windows, menu bars, view headers and other surfaces that are not lists */
	--font: #eff0f1; /* default text and icon color */
	--font-highlight: #8bdcfd; /* hovered links in markdown views */
	--font-hint: #898b8d; /* hint text of text inputs (the placeholder in HTML), and secondary text such as calendar weekdays */
	--font-selected-pressed: #eff0f1; /* text and icons on primary-colored backgrounds: selected rows, selected text and pressed buttons */
	--button-back: #30353a; /* button background; also tooltips, menu separators and inline code */
	--button-border: #6b6f73; /* border of buttons, text inputs, combo boxes, spin boxes and list boxes */
	--check-border: var(--button-border); /* outline of empty check boxes and radio buttons; defaults to --button-border, override it when that border is too faint to show an empty box */
	--button-radius: 2dp; /* corner radius of buttons, inputs and check boxes */
	--base-horizontal-padding: 5dp; /* inner horizontal spacing of buttons, inputs and drop-down lists */
	--base-vertical-padding: 5dp; /* inner vertical spacing of buttons, inputs and drop-down lists */
	--border-width: 1dp; /* border width of buttons, inputs and other framed controls */
	--list-back: #232629; /* background of content areas: lists, tables, trees, inputs, text editors and markdown views */
	--list-back-alt: #1b1e20; /* alternate content background: tabs in a tab bar viewport and alternating table rows */
	--separator: #31363b; /* separator lines: list and row dividers, splitter handles, rules and window decorations */
	--item-hover: #284150; /* background of hovered list items, rows and header columns */
	--slider-back: #676a6e; /* slider track */
	--slider-button: #31363b; /* slider handle */
	--slider-border: #787b80; /* border of the slider handle */
	--scrollbar-border: #373a3d; /* border of the scroll bar track */
	--scrollbar-button: #4085a9; /* scroll bar thumb */
	--scrollbar-hback-hover: #606365; /* scroll bar track while hovered */
	--tab-back: #2b3034; /* background of unselected tabs */
	--tab-line: #616569; /* lines around tabs and the tab bar, and under markdown headings */
	--tab-active: #31363b; /* background of the selected tab */
	--tab-hover: #334e5e; /* background of hovered tabs, and of hovered cells in tables and trees that select cells */
	--tab-close: #909396; /* tab close button */
	--tab-close-hover: #863d47; /* tab close button while hovered */
	--tab-font-active: white; /* text and icon of the selected tab and of hovered tabs */
	--tab-font-inactive: #c0c5cc; /* text of unselected tabs */
	--icon: #b6bbc2; /* glyph icons of controls: drop-down arrows, spin box and scroll bar buttons, menu arrows */
	--icon-active: white; /* glyph icons of controls while hovered */
	--icon-back-hover: #eff0f1; /* background of hovered window decoration buttons (minimize, maximize and close) */
	--icon-back-alert: #e49aa2; /* background of the hovered close button of window decorations */
	--icon-line: #dbdbdd; /* glyph of window decoration buttons */
	--icon-line-hover: #3d4246; /* glyph of window decoration buttons while hovered */
	--menu-back: #2d3136; /* background of menus and pop-ups */
	--menu-font: #eff0f1; /* text of menu items */
	--menu-border: #616569; /* border of menus */
	--menu-font-active: white; /* text of the highlighted menu item and of the open menu bar button */
	--menu-font-disabled: #6e7275; /* text of disabled menu items and icons of disabled buttons */
	--floating-icon: #96999c; /* icons floating over content, such as the overlay buttons of editors and terminals */
	--term-back-color: #1e2127; /* background of the console (eepp's console widget, not the terminal) */
	--term-font-color: #abb2bf; /* text of the console (eepp's console widget, not the terminal) */
	--highlight-primary: #FFFFFF7A; /* check boxes inside selected rows, where the primary color would not stand out */
	--disabled-color: #727679; /* text, icons and fills of disabled widgets */
	--disabled-border: #43474c; /* borders and selected rows of disabled widgets */
	--check-disabled-border: var(--disabled-border); /* outline of disabled check boxes and radio buttons; defaults to --disabled-border, override it when that border is too faint */
	--theme-error: #ff4040; /* text or background of errors, such as removed lines in diffs and failed searches */
	--theme-warning: #ffff40; /* text or background of warnings, and marked text in markdown */
	--theme-success: #40ff40; /* text or background of successes, such as added lines in diffs */
}

TabWidget {
	droppable-hovering-color: #FFFFFF20; /* the color drawn over a tab widget that accepts a dropped tab or widget */
}
```

`--check-border` and `--check-disabled-border` follow other variables by default. Declare them
only when the borders of a palette are too faint for an empty check box to be visible. The Tokyo
Night themes, for example, use a palette color for both:

```css
:root {
	--inherit-base-theme: true;
	--button-border: #0f0f14;
	--check-border: #414868;
	--check-disabled-border: #3b4261;
}
```
