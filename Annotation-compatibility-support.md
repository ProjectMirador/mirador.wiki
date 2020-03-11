### Annotation compatibility support in Mirador 3

M3 Supported Type | M3 Class | IIIF Pres v2.x | IIIF Pres v3.x | Supported Selectors
--- | --- | --- | --- | ---
[IIIF - AnnotationList](https://iiif.io/api/presentation/2.1/#annotation-list) | `AnnotationList` | ✅  | 
[Open Annotation - Annotation](http://openannotation.org/spec/core/core.html) | `AnnotationResource` | ✅  | | `SvgSelector`, `FragmentSelector`
[IIIF - AnnotationPage](https://iiif.io/api/presentation/3.0/#55-annotation-page) | `AnnotationPage` | | ✅ 
[Web Annotation - Annotation](https://www.w3.org/TR/annotation-model/#annotations) | `AnnotationItem` | | ✅ | `FragmentSelector`
