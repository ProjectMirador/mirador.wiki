Increasingly, Mirador is taking advantage of the [publish-subscribe pattern](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern) to provide information about the current state of Mirador, often changed through actions by the user.

This pub/sub pattern can be used in functionality in Mirador, as well as from external applications that developers wish to have interact with Mirador.

### Published events in Mirador (Work in Progress)
Event Name | Arguments | Description
------------- | ------------- | ------------- 
catchAnnotationsLoaded.[WindowID] | Array of CATCH annotations
catchAnnotationDeleted.[WindowID] | Annotation ID
catchAnnotationUpdated.[WindowID] | CATCH annotation as JSON
catchAnnotationCreated.[WindowID] | Response from CATCH as JSON
overlaysRendered.[WindowID] | None      
tooltipViewerSet.[WindowID] | None
disableRectTool.[WindowID] | None
annotationEditorAvailable.[WindowID] | None
enableRectTool.[WindowID] | None
annotationDeleted.[WindowID] | Annotation ID
annotationUpdated.[WindowID] | Annotation as OA
annotationEditorAvailable.[WindowID] | None
disableTooltips.[WindowID] | None
enableTooltips.[WindowID] | None
annotationCreated.[WindowID] | Annotation as OA, OpenSeadragon Overlay
enableTooltips.[WindowID] | None
saveControllerConfigUpdated | None
manifestPanelWidthChanged | width