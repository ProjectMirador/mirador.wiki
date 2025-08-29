# Overview


Mirador’s plugin system supports two types of plugins, **add** plugins and **wrap** plugins. The plugin system is powerful, but using it requires some understanding Mirador’s architecture, especially the split between **containers** and **components.** 

In Mirador, **components** are stateless UI / presentational components. These are `.jsx` files that live in `/src/components`.

**Containers** connect to state in our Redux store, add any plugin wrappers or other Higher Order Components, and export the result. These are `.js` files that live in `src/containers`.

Each UI unit comes in a pair. For example, we have `src/components/CanvasInfo.jsx` and `src/containers/CanvasInfo.js`.

In our plugin system, **add** plugins are relevant to **components,** while **wrap** plugins are relevant to **containers.**

This page is a conceptual overview. For more specifics on how to write your own plugins, see other Wiki pages (add link), as well as examples in the `mirador-integration` repository (add link).

## Add plugins

**Add** plugins allow React components to be dynamically extended by **injecting external components** at predefined points in the UI / component tree. The React hook `usePlugins(targetComponent)` is how we grab **add** plugins for a specific component. `usePlugins` is called in Mirador **UI components**, which live under the `/components` directory, such as `/src/components/AttributionPanel.jsx`

### Key elements:

- **`PluginContext`** – Holds a map of available plugins for various target components.
    
    This is a React context holding information such as: 
    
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
    ```
    
- **`usePlugins(targetName)`** – Retrieves **add** plugins for a specific target.
    - This React hook is basically a lookup utility. It pulls from the `PluginContext` to find the add plugins for a specific target component.
- **`PluginHook`** – This is the plugin injector. It renders relevant plugins assigned to a target.
### Usage examples
Render all plugins that are registered for the `AttributionPanel` location:
```jsx
<PluginHook targetName="AttributionPanel" {...pluginProps} />
```
Any plugin registered under `WindowTopBarPluginMenu` will render inside the top-bar dropdown menu, and receive the `handleClose` function:
```jsx
<PluginHook targetName="WindowTopBarPluginMenu" handleClose={handleMenuClose} {...pluginProps} />
```

## Wrap plugins

Wrap plugins allow you to decorate or modify core Mirador components by wrapping them — used to add context providers, event tracking, or logic to affect the entire component behavior. 

Unlike add plugins, which are rendered inside components, **wrap** plugins are Higher-Order Components (HOCs) that wrap around the entire component. Wrap plugins can intercept props or. inject context before the UI component is rendered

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

* **`withPlugins(targetName)`** – Wraps the target component with all registered wrap plugins for the given targetName.

### Wrap plugins receive:

* `targetProps`: All props passed to the original component

* `TargetComponent`: The unwrapped component class/function

* `children`: The original rendered component

### Usage

In `/src/containers/CanvasInfo.js`, the container wraps the component with both Redux `connect()` and `withPlugins()`:
```js
const enhance = compose(
  connect(mapStateToProps),
  withPlugins('CanvasInfo')
);

export default enhance(CanvasInfo);
```
This means any plugin registered under `CanvasInfo.wrap` will wrap around the base `CanvasInfo` component.