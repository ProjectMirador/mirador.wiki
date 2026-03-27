### Annotation display compatibility support in Mirador 4 and 3

Mirador Supported Type | Mirador Class | IIIF Pres v2.x | IIIF Pres v3.x | Supported Selectors
--- | --- | --- | --- | ---
[IIIF - AnnotationList](https://iiif.io/api/presentation/2.1/#annotation-list) | `AnnotationList` | ✅  | 
[Open Annotation - Annotation](http://openannotation.org/spec/core/core.html) | `AnnotationResource` | ✅  | | `SvgSelector`, `FragmentSelector`
[IIIF - AnnotationPage](https://iiif.io/api/presentation/3.0/#55-annotation-page) | `AnnotationPage` | | ✅ 
[Web Annotation - Annotation](https://www.w3.org/TR/annotation-model/#annotations) | `AnnotationItem` | | ✅ | `SvgSelector`, `FragmentSelector`

### Annotation Creation

Annotation creation is not included with the default build. Annotation creation tools can be added via plugin. 

For Mirador 4, See [TETRAS-IIIF/mirador-annotation-editor](https://github.com/TETRAS-IIIF/mirador-annotation-editor) 

For Mirador 3, See [projectmirador/mirador-annotations](https://github.com/ProjectMirador/mirador-annotations) (Unmaintained now) for more information and configuration examples.