# Overview

## Pages

- [Add Plugins](https://github.com/ProjectMirador/mirador/wiki/Architecture-overview:-Add-plugins)
- [Wrap Plugins](https://github.com/ProjectMirador/mirador/wiki/Architecture-overview:-Wrap-plugins)
- [Writing your own plugin](https://github.com/ProjectMirador/mirador/wiki/Creating-a-Mirador-4-Plugin)
- [Plugin integration example repository](https://github.com/ProjectMirador/mirador-integration)

Mirador’s plugin system supports two types of plugins: **add** plugins and **wrap** plugins. The system is powerful, but using it effectively requires some understanding of Mirador’s architecture — particularly the distinction between **containers** and **components**.

In Mirador:

- **Components** are stateless, presentational UI elements. These are `.jsx` files located in `/src/components`.
- **Containers** connect components to the Redux store, apply plugin wrappers or other Higher-Order Components (HOCs), and export the final enhanced version. These are `.js` files located in `/src/containers`.

Each UI element typically has a paired structure:

| Component File                      | Container File                      |
|------------------------------------|-------------------------------------|
| `/src/components/CanvasInfo.jsx`   | `/src/containers/CanvasInfo.js`     |

In the plugin system:

- **Add** plugins are used with **components**.
- **Wrap** plugins are used with **containers**.

> 📝 _This page is a conceptual overview. For details on writing your own plugins, see other Wiki pages (add link), and explore examples in the `mirador-integration` repository (add link)._

