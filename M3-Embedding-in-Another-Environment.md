# Embedding Mirador

```diff
- Until the maintainers deem the documentation has matured and marks so, contents 
- presented here should be considered to be an ongoing collaborative work that will 
- keep changing upon trials and errors.
```


## In an HTML document with JavaScript

## As a child component of a React App

You can import Mirador components directly from the source. For example, install the npm package
```
npm install mirador@3.0.0-alpha.2
```
and access the code under `node_modules/mirador/dist/es`:
```javascript
import React from 'react'
import { Provider } from 'react-redux'
import MiradorApp from 'mirador/dist/es/src/containers/App'
import createStore from 'mirador/dist/es/src/state/createStore'
import settings from 'mirador/dist/es/src/config/settings'
import * as actions from 'mirador/dist/es/src/state/actions'

class Mirador extends React.Component {
  constructor(props) {
    super(props)
    this.state = {}
  }

  componentWillMount() {
    const store = createStore()
    settings.id = 'my-mirador'
    settings.theme.palette.type = 'dark'
    store.dispatch(actions.setConfig(settings))
    store.dispatch(actions.setWorkspaceAddVisibility(true))
    this.setState({ store: store })
  }

  render() {
    return (
      <Provider store={this.state.store}>
        <MiradorApp/>
      </Provider>
    )
  }
}
```
The above snippet just shows that you need to pass a redux store with some initialization to the Mirador `App` container. Depending on your need you may want to keep the store in a place where it won't get re-created each time the parent component re-renders itself.