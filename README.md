# Home Assistant Swipe Navigation
**Swipe through Home Assistant Dashboard views**

[![Last commit](https://img.shields.io/github/last-commit/LookedPath/hass-swipe-navigation)](https://github.com/LookedPath/hass-swipe-navigation/commits/main)

![preview](./example.gif)

This is [LookedPath’s fork](https://github.com/LookedPath/hass-swipe-navigation) of [Swipe Navigation by zanna-37](https://github.com/zanna-37/hass-swipe-navigation). It allows dashboard swipes to start on `vehicle-status-card`. Other swipe exceptions still apply.

## Features:
* Animated swiping through Dashboard views
* Configure views to skip over
* Set the swipe length needed
* Option to disable browsers default swipe actions.
* Option to wrap from first view to last view and vice versa
* Supports RTL languages
* Correctly ignores swipes over certain elements (e.g. sliders or maps)

## Installation

Load only one copy of Swipe Navigation. Remove any existing upstream installation before installing this fork.

### HACS

1. In HACS, open the three-dot menu and select **Custom repositories**.
2. Add `https://github.com/LookedPath/hass-swipe-navigation` as a **Dashboard** repository (called **Plugin** in older versions).
3. Open **Home Assistant Swipe Navigation**, check that the repository owner is **LookedPath**, and download the release. Reload the browser when prompted.

If there is no release with the latest changes, build from source using the instructions below.

### Manual installation

Download `swipe-navigation.js` from [this fork’s releases](https://github.com/LookedPath/hass-swipe-navigation/releases). To build the current `main` branch instead, run these commands with Git, Node.js and npm installed.

```bash
git clone https://github.com/LookedPath/hass-swipe-navigation.git
cd hass-swipe-navigation
./scripts/build.sh
```

Copy the downloaded file or `dist/swipe-navigation.js` to `/config/www/hass-swipe-navigation/swipe-navigation.js` on your Home Assistant server. Add it under **Settings → Dashboards → Resources** as a JavaScript module, or use this YAML resource entry.

```yaml
url: /local/hass-swipe-navigation/swipe-navigation.js?v=1
type: module
```

Increment `v` after each manual update and refresh the browser.

## Config:
**If you just want to use the default config values you don't need to add a config at all.**

If you want to modify the configuration, place it in the root of your dashboard configuration under the `swipe_nav` element (see example below).

**Config Options:**

| Name               |  Type   | Default | Description                                                                                                                                                                  |
|--------------------|:-------:|:-------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| animate            | string  | `none`  | Swipe animations. Can be: `none`, `swipe`, `fade`, `flip`. The swipe animation should be considered experimental and depending on your setup may appear buggy.               |
| animate_duration   | number  |  `200`  | Swipe animation's duration in milliseconds.                                                                                                                                  |
| edge_margin        | number  |   `0`   | Width in pixels of a strip along the left and right screen edges where swipes are ignored, so edge gestures (e.g. swiping in to open the sidebar) keep working. `0` disables it. |
| enable             | boolean | `true`  | Enable or disable the swipe navigation.                                                                                                                                      |
| enable_mouse_swipe | boolean | `false` | Enable or disable the swipe navigation via mouse.                                                                                                                            |
| enable_on_subviews | boolean | `true`  | Enables swipe navigation while on subviews. <br>⚠️ _Note the difference between this and `skip_subviews`, which skips over subviews while navigating **from** regular views._ |
| logger_level       | string  | `warn`  | Set logging level. Possible values are: `verbose`, `debug`, `info`, `warn`, `error`.                                                                                         |
| prevent_default    | boolean | `false` | Prevent the browsers default horizontal swipe actions.                                                                                                                       |
| skip_subviews      | boolean | `true`  | Automatically skip subviews.                                                                                                                                                 |
| skip_tabs          | string  |         | A comma separated list of views to skip when swiping. e.g., `1,3,5`.<br>⚠️ _Note that tabs count starts at `0`, so the first is `0`, second is `1`, and so on._               |
| swipe_amount       | number  |  `15`   | Minimum percent of screen needed to be swiped in order to navigate.                                                                                                          |
| wrap               | boolean | `true`  | Wrap from first tab to last tab and vice versa.                                                                                                                              |
| ~~skip_hidden~~    | boolean | `true`  | Automatically skip hidden tabs.<br>⚠️ _Setting this to `false` is deprecated and poses a security risk as it allows a user to reveal a tab they don't have access to._        |


**Example:**

Don't just copy the example, it won't fit your needs. Build your own using the config options above.

```yaml
# You don't necessarily need a configuration.
# Add only the options that differ from the default values.
swipe_nav:
  wrap: false
  enable_mouse_swipe: true
  animate: swipe
  skip_tabs: 5,6,7,8
  prevent_default: true
  swipe_amount: 30
  
views:
```

If you need help, Mark Watt has an excellent video covering the configuration [in this youtube video](https://www.youtube.com/watch?v=03IPN9lBEfE&t=663s).

## Contributing

Open [issues](https://github.com/LookedPath/hass-swipe-navigation/issues) or [pull requests](https://github.com/LookedPath/hass-swipe-navigation/pulls) here for changes specific to this fork.

### For developers
Have a look at the [CONTRIBUTING](./CONTRIBUTING.md) file.

## Thank you
* [@zanna-37](https://github.com/zanna-37) maintains the upstream project.
* [@maykar](https://github.com/maykar) The original author of this project.

## Star History
[![Star History Chart](https://api.star-history.com/svg?repos=LookedPath/hass-swipe-navigation&type=Date)](https://star-history.com/#LookedPath/hass-swipe-navigation&Date)
