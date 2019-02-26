## Resolved
- Build components as classes by default to avoid unnecessary code thrashing
- [Keep store connected components in separate files](https://github.com/ProjectMirador/mirador/wiki/M3-Keep-store-connected-components-in-separate-files)
- Components should be [named exports](https://developer.mozilla.org/en-US/docs/web/javascript/reference/statements/export#Using_named_exports)
## Pending
- Policy on SVGs: should they live in the code? Should they be in a separate package? Served up by a static server? 
- Naming convention: should action creators share a name with the action? (e.g. `addWindow` and `ADD_WINDOW`)