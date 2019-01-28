- This is the ui component tree of Mirador 3. It should serve as an overview for developers. 
- Components that only have technical purposes (e.g. wrapper components for connecting to redux store) have been ommited for the sake of quick orientation. 
- This document is a draft may be outdated. It needs to get updated while Mirador 3 evolves.

```
Material-UI components have a leading @

- App
  - @CssBaseline
  - Workspace
    - Window *
      - WindowViewer
        - OSDViewer
          - ViewerNavigation
        - ThumbnailNavigation
      - WindowTopBar
        - @AppBar
          - @Toolbar
            - @Typography
            - WindowTopBarButtons
      - WindowSideBar
        - @Drawer
          - @List
            - WindowSideBarButtons
      - CompanionWindow
        - @Drawer        
  - WorkspaceControlPanel
    - @Drawer
      - @Menu
        - ManifestForm
        - ManifestListItem *
      - @List
        - @Fab
          - @AddIcon
        - WorkspaceControlPanelButtons
```
