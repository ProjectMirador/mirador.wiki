Sample setting bundles for implementers. See options in [config/settings.js](https://github.com/ProjectMirador/mirador/blob/master/src/config/settings.js)

## Single-item view
View a single item and restrict user's ability to tinker with Workspace settings.
```javascript
{
  // For more info about adding and configuring languages in Mirador, see: 
  // https://github.com/ProjectMirador/mirador/wiki/M3-Internationalization-(i18n) 
  language: 'en', // Set default language display here. 
  availableLanguages: { // All the languages available in the language switcher
    de: 'Deutsch',
    en: 'English',
  },
  window: {
    allowClose: false,
	defaultSideBarPanel: 'attribution',
	sideBarOpenByDefault: true,
  },
  workspace: {
	showZoomControls: true,
    type: 'mosaic', // Which workspace type to load by default. Other possible values are "elastic"
  },
  workspaceControlPanel: {
    enabled: false,
  },
}
```
## Gallery viewer

## Museum mode

## Researcher Workspace