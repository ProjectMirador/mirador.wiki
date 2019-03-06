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

You can override any of these keys/values with your own.

```javascript
var miradorInstance = Mirador.viewer({
  id: 'mirador',
  theme: {
    palette: {
      type: 'dark',
      primary: {
        main: '#8c1515'
      }
    }
  }
});
```
![screen shot 2019-02-13 at 4 51 57 pm](https://user-images.githubusercontent.com/1656824/52752384-d45a9800-2faf-11e9-99e2-e608db6d747f.png)

### Configuring dynamically

You can also dynamically configure a Mirador instance.

```javascript
var action = miradorInstance.actions.updateConfig({
  theme: {
    palette: {
      type: 'dark',
      primary: {
        main: '#8c1515'
      }
    }
  }
});
miradorInstance.store.dispatch(action);
```
## Mirador defaults
### Default palette
Hex values for the default Mirador palette can be found under `theme` in [config/settings.js](https://github.com/ProjectMirador/mirador/blob/master/src/config/settings.js)
### Palette to Component Mappings 
* Application bar: primary - main
* Workspace surface: surface - dark
* Window surface: primary - dark
* Window top bar: primary - light
* Thumbnail strip surface: primary - dark
* Selection controls: secondary
* Buttons: secondary
* FABs: secondary
* Chips: secondary
* Text links: secondary
