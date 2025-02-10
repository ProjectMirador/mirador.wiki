You can use Vite to quickly set up a new React project. Because Mirador is built with React, plugins need to be built using the same framework. 

Vite is what we use in Mirador core to run development servers, testing, and to package the final library.

### Setting up
`npm create vite@latest`

Select your options along these lines:

```
? Project name: › my-mirador-plugin
? Select a framework: › React
? Select a variant: › JavaScript
cd my-mirador-plugin
npm install
```

You can now run `npm run dev` and browse to the url provided by Vite.

From here you should edit Vite's default config to distribute in **Library Mode**. This will allow others to import your plugin as a packaged library. See the [Mirador Download Plugin](https://github.com/ProjectMirador/mirador-dl-plugin/blob/main/vite.config.js#L37) and [Vite's documentation](https://vite.dev/guide/build#library-mode) for reference.

**Note:** Vite is definitely not required, it is just a tool we find handy for setting up and building plugins. You can design your framework as desired. React is the only requirement.

### Dependencies
Once you have a scaffolded React app, make sure the dependencies play well with Mirador 4.
* React version requirement of React 18+
* Material UI 5.


### Plugin conventions

Three properties are required: `name`, `target`, and `mode`.

```
{
  name: 'Demo',
  target: 'WindowTopBarPluginMenu',
  mode: 'add',
}
```

You can also pass additional properties `mapStateToProps` and `mapDispatchToProps` which take a function as a value and work similarly to their counterparts in redux and Mirador.

### Default exports
To enable robust functionality, packages may contain multiple plugins that act in concert together. We encourage plugin publishers to publish individual plugins in a package as exports. However, we also recommend publishing the default export as an array of the plugins that are used together. This way they can be more easily imported and used by Mirador users.

### Translations (i18n)
Mirador Core re-exports the `useTranslation` hook from the `react-i18next` for downstream consumers (i.e. plugin developers). 

If you use translation in your plugin, you need to import `useTranslation` from Mirador:

✅ `import { useTranslation } from 'mirador'`

❌ `import { useTranslation } from 'react-il8next'`

These hooks assume you have a functional component. If you still using class-based components from React, you can use the `withTranslation` HOC that we also export from Mirador 4 Core.


### Add plugins
Add plugins are only supported for a predefined set of components:

* `Window`
* `BackgroundPluginArea`
* `WindowTopBarPluginMenu`
* `WorkspaceControlPanelButtons`
* `WorkspaceMenu`
* `WorkspaceOptionsMenu`





