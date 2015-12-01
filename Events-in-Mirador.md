Increasingly, Mirador is taking advantage of the [publish-subscribe pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) to provide information about the current state of Mirador, often changed through actions by the user.

This pub/sub pattern can be used in functionality in Mirador, as well as from external applications that developers wish to have interact with Mirador.

### Published events in Mirador (Work in Progress)
Event Name | Arguments | Description
------------- | ------------- | ------------- 
annotationCreated.[WindowID] | Annotation as OA, OpenSeadragon Overlay
annotationDeleted.[WindowID] | Annotation ID
annotationEditorAvailable.[WindowID] | None
annotationListLoaded.[WindowID] | None
annotationUpdated.[WindowID] | Annotation as OA
bottomPanelSet.[WindowID] | Boolean indicating visibility
catchAnnotationsLoaded.[WindowID] | Array of CATCH annotations
catchAnnotationDeleted.[WindowID] | Annotation ID
catchAnnotationUpdated.[WindowID] | CATCH annotation as JSON
catchAnnotationCreated.[WindowID] | Response from CATCH as JSON
currentCanvasIDUpdated.[WindowID] | Current Canvas ID
disableRectTool.[WindowID] | None
disableTooltips.[WindowID] | None
enableRectTool.[WindowID] | None
enableTooltips.[WindowID] | None
focusUpdated | None
imageBoundsUpdated | { WindowID, OpenSeadragon Bounds }
layoutChanged | Layout
manifestPanelWidthChanged | width
manifestQueued | Manifest as JSON, Repository Location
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
