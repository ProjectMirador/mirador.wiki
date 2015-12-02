Increasingly, Mirador is taking advantage of the [publish-subscribe pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) to provide information about the current state of Mirador, often changed through actions by the user.

This pub/sub pattern can be used in adding new functionality in Mirador, as well as from external applications that developers wish to have interact with Mirador.

### Published events in Mirador (Work in Progress)
Event Name | Arguments | Description
------------- | ------------- | ------------- 
annotationCreated.[WindowID] | Annotation as OA, OpenSeadragon Overlay | When a user clicks to save an annotation, publish the Open Annotation and its corresponding overlay element so that it can be saved to the annotation store
annotationDeleted.[WindowID] | Annotation ID | When a user clicks to delete an annotation, publish the annotation identifier so it can be removed from the annotation store
annotationEditorAvailable.[WindowID] | None | Indicate that the Rich Text Editor for annotations is initialized and ready
annotationListLoaded.[WindowID] | None | Publish every time Window's master annotation list is changed (through create, update, delete, search, etc)
annotationUpdated.[WindowID] | Annotation as OA | When a user clicks to save an existing annotation, publish the new Open Annotation so it can be saved to the annotation store
bottomPanelSet.[WindowID] | Boolean indicating visibility | Indicates current visibility of the bottom panel
catchAnnotationsLoaded.[WindowID] | Array of CATCH annotations | Publishes the CATCH-formatted list of annotations for a canvas after a successful search
catchAnnotationDeleted.[WindowID] | Annotation ID | Publishes the id of the annotation that was deleted from the CATCH store
catchAnnotationUpdated.[WindowID] | CATCH annotation as JSON | Publishes the CATCH-formatted annotation after a successful save
catchAnnotationCreated.[WindowID] | Response from CATCH as JSON | Publishes the CATCH-formatted annotation after a successful save
currentCanvasIDUpdated.[WindowID] | Current Canvas ID | When a user selects a new canvas, publish its id
disableRectTool.[WindowID] | None | Disable annotation drawing
disableTooltips.[WindowID] | None | Disable tooltip display through mouse over
enableRectTool.[WindowID] | None | Enable annotation drawing
enableTooltips.[WindowID] | None | Enable tooltip display through mouse over
focusUpdated | None | Indicate that a focus in any window has changed
imageBoundsUpdated | { WindowID, OpenSeadragon Bounds } | When the OpenSeadragon canvas has been panned or zoomed, publish the new OSD bounds and the associated window ID
layoutChanged | Layout | Publish when the layout of windows has changed (by adding/removing a slot, or creating a grid of slots)
manifestPanelWidthChanged | width | Publish when the browser window has been resized, causing a change in the width of the manifest gallery
manifestQueued | Manifest as JSON, Repository Location | 
manifestReceived |  Manifest as JSON
modeChange.[WindowID] | Annotation Mode - one of ['displayAnnotations', 'editingAnnotations', 'default']
osdOpen.[WindowID] | None
overlaysRendered.[WindowID] | None      
removeOverlay.[WindowID] | Annotation ID
saveControllerConfigUpdated | None
tooltipViewerSet.[WindowID] | None
updateAnnotationList.[WindowID] | None
windowAdded | { WindowID, Slot address }
windowRemoved | WindowID of Removed Window
windowSlotAdded | { WindowID, Slot address }
windowSlotAddressUpdated | { WindowID, Slot address }
windowUpdated | { WindowID, state of a specific window option }
removeTooltips.[WindowID] | None
