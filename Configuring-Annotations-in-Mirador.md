## Annotations in Mirador
## Displaying Annotations Linked from the Manifest
## Creating Annotations
## Setting Up a Backend Annotation Store
### Available Backends
#### [CATCH/Annotator](https://github.com/annotationsatharvard/catcha)
## Enabling Mirador to Communicate With this Backend
### Available Adaptor Modules
#### [CatchEndpoint](https://github.com/IIIF/mirador/blob/master/js/src/annotations/catchEndpoint.js)
#### SimpleAnnotationServer
#### Elastic Search
#### Triannon
### Necessary Configuration Options
#### Required Options
```javascript
{
 "name" : "Name of backend",
 "module" : "NameEndpoint" (e.g. CatchEndpoint)
}
```
#### Module-specific Options 
```javascript
{
 "name" : "Name of backend",
 "module" : "NameEndpoint", //e.g. CatchEndpoint
 "options" : {
   key1 : value1, //whatever the endpoint needs, such as URL, API Key, etc
   key2 : value2
 }
}
```