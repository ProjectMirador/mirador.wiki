Sample setting bundles for implementers. See options in [config/settings.js](https://github.com/ProjectMirador/mirador/blob/master/src/config/settings.js)

## Single-item view (Work-in-progress, See: [#2378](https://github.com/ProjectMirador/mirador/issues/2378))
```javascript
{
  language: 'en', // Set default language display here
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

## Researcher Workspace