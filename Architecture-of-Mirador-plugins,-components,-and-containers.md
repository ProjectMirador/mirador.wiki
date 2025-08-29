# Overview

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

---

## Add plugins

**Add** plugins allow React components to be dynamically extended by **injecting external components** at predefined locations in the component tree.

These are typically used to insert new UI elements into existing views.

The `usePlugins(targetName)` hook is how components discover what plugins have been registered for them. This hook is called within Mirador **components**, such as `/src/components/AttributionPanel.jsx`.

### Key elements

- **`PluginContext`** – A React context holding a plugin map for different targets:
  
  ```jsx
  {
    AttributionPanel: {
      add: [
        { component: CustomLicenseNotice }
      ]
    },
    WindowTopBarPluginMenu: {
      add: [
        { component: CustomTopBarMenuItem }
      ]
    }
  } 
- **`usePlugins(targetName)`** – A React hook that returns all add plugins registered for a given target component.
- **`PluginHook`** – A utility component that renders the matching add plugins for a given targetName.

### Usage examples
Render all plugins that are registered for the `AttributionPanel` location:
```jsx
<PluginHook targetName="AttributionPanel" {...pluginProps} />
```
Render all plugins registered for the WindowTopBarPluginMenu location, passing down `handleClose`:
```jsx
<PluginHook targetName="WindowTopBarPluginMenu" handleClose={handleMenuClose} {...pluginProps} />
```

## Wrap plugins
Wrap plugins allow you to decorate or modify core Mirador components by wrapping them with Higher-Order Components (HOCs). They could be used to:
* Inject context providers
* Add behavior like logging or analytics
* Modify props or override functionality before rendering

Wrap plugins are not rendered inside components like add plugins — instead, they wrap the entire component externally at the container level.
Wrap plugins are registered under the `wrap` key in the `PluginContext`, and applied at the container level.

Mirador uses the HOC factory function `withPlugins(targetName)` to apply all registered wrap plugins for a component.

### Key elements:

* **`PluginContext`** – Same context as with add plugins. Wrap plugins are stored under a different key:
```jsx
{
  CanvasInfo: {
    wrap: [
      { component: MyCanvasInfoWrapper }
    ]
  }
}
```

* **`withPlugins(targetName)`** – An HOC that wraps the target component with all wrap plugins registered under that targetName.

### Wrap plugins receive:

| Prop             | Description                                 |
|------------------|---------------------------------------------|
| `targetProps`     | All props passed to the original component  |
| `TargetComponent` | The unwrapped component class/function      |
| `children`        | The original rendered component             |

### Usage

In `/src/containers/CanvasInfo.js`, the container wraps the component with both Redux `connect()` and `withPlugins()`:
```js
const enhance = compose(
  connect(mapStateToProps),
  withPlugins('CanvasInfo')
);

export default enhance(CanvasInfo);
```
This means:
* CanvasInfo will be enhanced with props from Redux
* Any plugin registered under `CanvasInfo.wrap` will be applied as wrappers around the component

## Comparison Table
Plugin Type | Target Location | Registered In | Used In | Injects At Runtime
-- | -- | -- | -- | --
add | Component .jsx | PluginContext.add | <PluginHook> | Inside the component tree
wrap | Container .js | PluginContext.wrap | withPlugins() | Around the entire component