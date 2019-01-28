- This is a simplified tree of the ui components of Mirador 3. 
- It should serve as an quick overview for developers.
- You can inspect the detailed component tree in the react development tools but it is harder to read.
- For the sake of quick orientation attributes and pure technical components and have been ommited here.
- This document is a draft and may be outdated. It needs to get updated while Mirador 3 evolves.

```
@ Material-UI components
* List item components that can occur multiple times.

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
Additional resources that may help us keep track of this level of detail:
#### React Cosmos
An integrated demo environment that allows users to experiments with and see components in isolation. Enforces a functional, stateless paradigm for provable reusability.
https://github.com/react-cosmos/react-cosmos

#### React Storybook
Similar, less featureful, concept with a more established history.
https://storybook.js.org/