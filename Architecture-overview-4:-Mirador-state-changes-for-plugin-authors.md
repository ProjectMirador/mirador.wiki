Mirador uses React for its UI and Redux for state management. If you're building a plugin for Mirador and want to respond to user actions or state changes (like opening a window, selecting a canvas, or updating layout), this info will help.

Redux uses:

* **Actions** – objects describing what happened
* **Reducers** – functions that update the state
* **Selectors** – helper functions to read parts of the state
* **Middleware** – logic that can run between actions and reducers

Plugin authors might want to respond to state changes. This is an example of an analytics plugin that wants to know when a canvas is set. 
Mirador emits an action, which plugin authors can "listen" for.

```js
import { all, put, select, takeEvery } from 'redux-saga/effects'
import { ActionTypes, getManifest } from 'mirador'

/** Log canvas selection */
function* onSetCanvas({ type, windowId, canvasId }) {
  const { id: manifestId } = yield select(getManifest, { windowId })

  console.log('Canvas selected:', {
    manifestId,
    canvasId,
    action: type,
  })
}

/** Main saga that wires up listeners */
function* analyticsSaga() {
  yield all([
    takeEvery(ActionTypes.SET_CANVAS, onSetCanvas),
    // Add more listeners if desired
  ])
}

export default {
  // Mirador looks for a saga export
  saga: analyticsSaga,
  component: () => null, // No UI component needed
}

```

There are two key imports here. 
* `ActionTypes`, which are all the actions you can listen for from Mirador. A list of all ActionTypes is listed at the end of this file.
* `getManifest`, which is a selector exported from Mirador for reading the state.

For a similar plugin in the real world, see [Stanford's analytics plugin](https://github.com/sul-dlss/sul-embed/blob/1c749835d9b59723c71e380a6f114ba9d5eefbc5/app/javascript/src/mirador/plugins/analyticsPlugin.js).

The plugin can be included in Mirador's typical plugin array on initialization ([related example here](https://github.com/sul-dlss/sul-embed/blob/1c749835d9b59723c71e380a6f114ba9d5eefbc5/app/javascript/src/mirador/init.js#L88)).


### ActionTypes
| Action Type                    | Action Payload Schema                                                                 |
|-------------------------------|----------------------------------------------------------------------------------------|
| ADD_COMPANION_WINDOW  | `{ id: string, payload: { id: string, windowId: string, content?: any, position?: any, ... }, windowId: string }`         |
| UPDATE_COMPANION_WINDOW | `{ id: string, payload: object, windowId: string }`                                                                     |
| REMOVE_COMPANION_WINDOW | `{ id: string, windowId: string }`                                                                                      |
| TOGGLE_TOC_NODE       | `{ id: string, payload: { [nodeId: string]: { expanded: boolean } }, windowId: string }`                                  |
| UPDATE_WINDOW                 |                                                                                        |
| REQUEST_CANVAS_ANNOTATIONS    | `{ windowId: string, canvasId: string }`                                              |
| HOVER_ANNOTATION              | `{ windowId: string, annotationIds: Array<string> }`                                  |
| REQUEST_ANNOTATION            | `{ targetId: string, annotationId: string }`                                          |
| RECEIVE_ANNOTATION            | `{ targetId: string, annotationId: string, annotationJson: object }`                 |
| RECEIVE_ANNOTATION_FAILURE    | `{ targetId: string, annotationId: string, error: string }`                          |
| DESELECT_ANNOTATION           | `{ windowId: string, annotationId: string }`                                          |
| SELECT_ANNOTATION             | `{ windowId: string, annotationId: string }`                                          |
| TOGGLE_ANNOTATION_DISPLAY     | `{ windowId: string }`                                                                |
| FOCUS_WINDOW                  |                                                                                        |
| SET_WORKSPACE_FULLSCREEN      |                                                                                        |
| SET_WORKSPACE_VIEWPORT_POSITION |                                                                                     |
| ADD_MANIFEST                  |                                                                                        |
| ADD_WINDOW                    |                                                                                        |
| ADD_ERROR                     |                                                                                        |
| IMPORT_CONFIG                 |                                                                                        |
| IMPORT_MIRADOR_STATE          |                                                                                        |
| SET_CANVAS             | `{ windowId: string, canvasId: string, visibleCanvases: Array<string>, preserveViewport: boolean, ...options }` |
| MAXIMIZE_WINDOW               |                                                                                        |
| MINIMIZE_WINDOW               |                                                                                        |
| UPDATE_WINDOW_POSITION        |                                                                                        |
| SET_WINDOW_SIZE               |                                                                                        |
| REMOVE_WINDOW                 |                                                                                        |
| PICK_WINDOWING_SYSTEM         |                                                                                        |
| REQUEST_MANIFEST              |                                                                                        |
| RECEIVE_MANIFEST              |                                                                                        |
| RECEIVE_MANIFEST_FAILURE      |                                                                                        |
| REMOVE_ERROR                  |                                                                                        |
| SET_CONFIG                    |                                                                                        |
| UPDATE_WORKSPACE              |                                                                                        |
| SET_WINDOW_THUMBNAIL_POSITION |                                                                                        |
| SET_WINDOW_VIEW_TYPE          |                                                                                        |
| SET_WORKSPACE_ADD_VISIBILITY  |                                                                                        |
| TOGGLE_WINDOW_SIDE_BAR        |                                                                                        |
| TOGGLE_DRAGGING               |                                                                                        |
| TOGGLE_ZOOM_CONTROLS          |                                                                                        |
| UPDATE_CONFIG                 |                                                                                        |
| REMOVE_MANIFEST               |                                                                                        |
| REQUEST_INFO_RESPONSE         |                                                                                        |
| RECEIVE_INFO_RESPONSE         |                                                                                        |
| RECEIVE_DEGRADED_INFO_RESPONSE|                                                                                        |
| RECEIVE_INFO_RESPONSE_FAILURE |                                                                                        |
| REMOVE_INFO_RESPONSE          |                                                                                        |
| UPDATE_WORKSPACE_MOSAIC_LAYOUT|                                                                                        |
| UPDATE_VIEWPORT        | `{ windowId: string, payload: object }`                                               |
| UPDATE_ELASTIC_WINDOW_LAYOUT  |                                                                                        |
| ADD_AUTHENTICATION_REQUEST        | `{ windowId: string, id: string, profile?: string }`                             |
| RESOLVE_AUTHENTICATION_REQUEST    | `{ id: string, tokenServiceId: string, ...props: object }`                       |
| REQUEST_ACCESS_TOKEN              | `{ serviceId: string, authId: string }`                                          |
| RECEIVE_ACCESS_TOKEN              | `{ authId: string, serviceId: string, json: object }`                            |
| RECEIVE_ACCESS_TOKEN_FAILURE      | `{ authId: string, serviceId: string, error: object }`                           |
| RESET_AUTHENTICATION_STATE        | `{ id: string, tokenServiceId: string }`  
| CLEAR_ACCESS_TOKEN_QUEUE      |                                                                                        |
| REQUEST_SEARCH                |                                                                                        |
| RECEIVE_SEARCH                |                                                                                        |
| RECEIVE_SEARCH_FAILURE        |                                                                                        |
| REMOVE_SEARCH                 |                                                                                        |
| SET_CONTENT_SEARCH_CURRENT_ANNOTATIONS |                                                                               |
| UPDATE_LAYERS                 |                                                                                        |
| ADD_RESOURCE     | `{ manifestId: string, manifestJson?: object, payload?: object }`           |
| REMOVE_RESOURCE  | `{ manifestId: string }`                                                    |
| SHOW_COLLECTION_DIALOG        |                                                                                        |
| HIDE_COLLECTION_DIALOG        |                                                                                        |
