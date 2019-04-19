_Note: This applies to Mirador 3.x_

Mirador uses [MaterialUI](http://material-ui.com) under the hood for most of its UI components. This allows you as an adopter to easily update the theme without having to rebuild the software.

The Mirador theme is based on MaterialUI's [default theme](https://material-ui.com/customization/default-theme/) and merges it with any configuration that you give 

While there is a lot of information within the MaterialUI docs, you may not need it all to get started. If you want, you can read more about how MaterialUI does theming here: https://material-ui.com/customization/themes/.

### Easy start

Taking the default as a starting point
![screen shot 2019-02-13 at 4 52 26 pm](https://user-images.githubusercontent.com/1656824/52752382-d3c20180-2faf-11e9-8ecf-7e61ae705cdb.png)

To get started theming Mirador, pass in a theme configuration through the config/settings.

```javascript
var miradorInstance = Mirador.viewer({
  id: 'mirador',
  theme: {
    palette: {
      type: 'dark'
    }
  }
});
```
This will use the MaterialUI "dark" palette.
![screen shot 2019-02-13 at 4 52 16 pm](https://user-images.githubusercontent.com/1656824/52752383-d3c20180-2faf-11e9-80ca-3111b563bde5.png)


The structure of theme is defined by MaterialUI here: https://material-ui.com/customization/default-theme/

You can override any of these keys/values with your own. For example, you can override color which is used on various UI elements (buttons, selection controls, etc.) by defining a new set of `secondary` colors. 

Plug your `main` color into [Material Design's color tool](https://material.io/tools/color/) to derive `light` and `dark` colors.

![hover-button](https://user-images.githubusercontent.com/5402927/54000257-9f97b780-40fb-11e9-83ad-b82afd45ee1a.gif)

![screen shot 2019-02-13 at 4 51 57 pm](https://user-images.githubusercontent.com/1656824/52752384-d45a9800-2faf-11e9-99e2-e608db6d747f.png)

```javascript
var miradorInstance = Mirador.viewer({
  id: 'mirador',
  theme: {
    palette: {
      type: 'dark',
      secondary: {
        light: '#c2493c',
        main: '#8c1515',
        dark: '#590000',
      },
    },
  },
});
```


### Configuring dynamically

You can also dynamically configure a Mirador instance. For example, you can paste the following into the browser console and view changes lives.

```javascript
var action = miradorInstance.actions.updateConfig({
  theme: {
    palette: {
      secondary: {
        light: '#c2493c',
        main: '#8c1515',
        dark: '#590000',
      },
    },
  },
});
miradorInstance.store.dispatch(action);
```
## Mirador defaults
### Default palette
The most up-to-date hex values for the default Mirador palette can be found under `theme` in [config/settings.js](https://github.com/ProjectMirador/mirador/blob/master/src/config/settings.js)
### Palette to Component Mappings 
#### Primary
* Workspace application bar
* Window top bar - currently focused window
* Thumbnail strip - current canvas
* Buttons
* Sidebar icons and active indicator
* FABs (e.g. Add resource button)

#### Secondary 
* Selection controls (toggles)
* Window options icons

#### Shades - Main 
* Window top bar - background

#### Shades - Light
* Hover

#### Shades - Dark
* Active item