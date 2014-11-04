Below is the development roadmap for Mirador 2.0. The scheduled release date is **January 16, 2015**. 

### Implemented as of October 31, 2014
* Object load window
* Single-image view
* Two-page view
* Scroll View
* Thumbnail view
* Thumbnail filmstrip
* Metadata view
* Table of contents
* Configurable workspaces
* Compare view
* Book-reading view

### In progress
* Make and view annotations
* Bookmark and state saving
* IIIF Image API compliance (1.1 and 2.0) 
* IIIF Presentation API compliance (1.0 and 2.0)
* New OpenSeadragon coordinate system
* Additional workspace configurations

### Backlog for 2.0 release

* Free-form mode
* Embed workspace
* Zen mode
* Visual and UX design review
* Dynamic ruler
* Image choice
* Detail images 
* Updated MetadataView 
* Non IIIF / Static Images

### Deferred post-2.0 release
* Transparency settings
* Transcription / translation views
* Mobile friendly /touch compatibility
* Full support for collections

### Implemented as of October 31, 2014
* **Single-image view**. View a single image from an image in the workspace using OpenSeadragon.
* **Two-page view**. Side-by-side, or “page-turn” view of two images simulating an open book or bound volume.  OpenSeadragon enables zooming and panning of both pages simultaneously. 
* **Scroll View**. A continuous horizontal scroll of all images in an object.  Clicking an image in scroll view will take the user to single-image view. 
* **Thumbnail view**. A gallery / grid view of thumbnails for all images in an object. Clicking an image in thumbnail view will take the user to single-image view.  
* **Thumbnail filmstrip**. A single row filmstrip of thumbnails can be displayed below the single image or two-page view to support navigation of the object.  Clicking an image in the filmstrip will take the user to that image or pair of images in the main viewport. 
* **Table of contents**. Displays a table of contents to the left of the image viewport that enables the user to navigate the object. Derived from labels of ranges defined in the manifest.  
* **Metadata view**. Basic metadata display derived from the manifest.  
* **Compare view**. A workspace configuration that allows the user to add different objects and images to two side-by-side viewports that can be independently controlled for comparison.  
* **Book-reading view**. A workspace configuration that displays a selected object in a single viewport in two-page view, with a horizontal thumbnail film-strip at the bottom of the viewport, and a table of contents to the left.  Optimized for a page-turned, book reading experience.  
* **Configurable workspaces**. Allows implementers of Mirador to create and enable specific workspace configurations.  
* **IIIF API compliance**. Mirador can be used with image resources that are made available by IIIF-compliant services.  It will support versions 1.1 and 2.0 of the IIIF Image API and versions 1.0 and 2.0 of the IIIF Presentation API.