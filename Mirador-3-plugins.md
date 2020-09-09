# Mirador 3 Plugins

## What is a plugin?
A Mirador plugin is a configured enhancement to the Mirador codebase, taking the form of:

```javascript
const plugin = {
  target: 'WorkspaceControlPanelButtons',
  mode: 'wrap',
  component: PluginComponent,
  connectOptions: additionalOptionsToPassToReduxConnect,
  mapStateToProps: mapStateToProps,
  mapDispatchToProps: mapDispatchToProps,
  reducers: {
    pluginState: pluginStateReducer,
  },
  saga: saga,
  value: 'Button thing', # Only available in a WindowSideBarButtons add plugin
};
```

This form enables a plugin to do the following:
1. Target an existing Mirador component
1. Either `wrap` or `add` itself to that component. Note: `add` is only available on certain components
1. Connect to the Mirador state using `mapStateToProps`, `mapDispatchToProps`, and `connectOptions` (see [Redux#connect](https://react-redux.js.org/api/connect))
1. provide custom `reducers` and a root `saga` for manipulating state.

The Mirador 3 plugin system is in active development. We invite the community to share their experiments and contributions in several areas:
- Add your example the [In Progress](https://github.com/ProjectMirador/mirador/wiki/M3---Mirador-3-plugins#in-progress) list below
- Share your plugin at Mirador Community Call
- Share your plugin on the Mirador tech group or the IIIF Slack #mirador-dev channel

See the [mirador-plugin-demos](https://github.com/ProjectMirador/mirador-plugin-demos) repo for implementation examples. 

## Integration
Here is an example of integrating Mirador plugins into an existing site: https://github.com/sul-dlss/sul-embed/blob/master/app/assets/javascripts/modules/m3_viewer.js#L97-L103

## In Progress 
 - [mirador-dl-plugin](https://github.com/ProjectMirador/mirador-dl-plugin) - Mirador download plugin [Demo](https://mirador-download-plugin.netlify.com/)
 - [mirador-share-plugin](https://github.com/ProjectMirador/mirador-share-plugin) - Mirador share plugin [Demo](https://mirador-share-plugin.netlify.com/)
 - [mirador-image-tools](https://github.com/ProjectMirador/mirador-image-tools) - Mirador image tools [Demo](https://mirador-image-tools.netlify.com/)
 - [mirador-plugin-demos](https://github.com/ProjectMirador/mirador-plugin-demos) - Demos and proof of concept work on Mirador 3 plugins
 - [catchpy-mirador-plugin](https://github.com/HarvardX/catchpy-mirador-plugin) - Mirador 3 plugin that hooks up an external annotation source (HarvardX Captchy system)
 - [mirador-annotot-plugin](https://github.com/ProjectMirador/mirador-annotot-endpoint-plugin) - Mirador 3 plugin that hooks up an external [annotot](https://github.com/mejackreed/annotot) endpoint
 - [mirador-annotations](https://github.com/projectmirador/mirador-annotations) - Annotation creation and editing plugin for Mirador 3 [Demo](https://mirador-annotations.netlify.app/)
 - [mirador-textoverlay](https://github.com/dbmdz/mirador-textoverlay) - A Mirador 3 plugin to display a selectable text overlay based on OCR or transcriptions [Demo](https://mirador-textoverlay.netlify.com/)