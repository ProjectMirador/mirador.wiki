# Configuring Mirador
Without much configuration, Mirador initialises with most of its features enabled by default. To create "stripped-down" views, features may be turned off or configured to behave differently through the initial configuration options. Several of the more common configurations are described here.

For a full list of configuration options, see the [[Complete Configuration API page|Complete-Configuration-API]]. Mirador uses the same configuration object for saving and managing its own state as you do for describing your preferences, so for an even more granular view, you can have a look at Mirador's internal default [settings file](https://github.com/IIIF/mirador/blob/master/js/src/settings.js). Any of these same options can be used on configuration.

## Getting Started
Mirador is initialised by a javascript function call. This function call takes a single argument: the javascript configuration object. You might be familiar with this pattern from using jQuery plugins. 

The configuration object is just a normal [javascript object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer), and looks something like this:

````javascript
{
optionName: optionValue
// More Options ...
}
````

The simplest valid configuration for mirador looks like this:

````javascript
 Mirador({
        id: "viewer",
        data: [
           {"manifestUri": "http://iiif/id/and/uri/of/your/manifest.json"}
        ]
      });
````

This will display a blank Mirador workspace with your manifest loaded into the manifest listing menu. 

![A blank Mirador Workspace. The user can add an object from the manifest listing at any time](https://cloud.githubusercontent.com/assets/145874/9024882/de8af50c-389d-11e5-822a-9d049e1abce5.png)

The `id:...` property above is a string of the `id` attribute of the DOM element where you want to put Mirador. Mirador will fit the size of this container, so you'll need to use CSS to make it the size and shape you want Mirador to take.

The `data: [...]` property, which is an array, contains a list of the IIIF Manifests you want your users to have access to in Mirador. Each manifest is an object (`{ ... }`), and have two valid properties: `manifestUri:...`, and `location:...`.

`manifestUri` is the URI (and @id field) of your [IIIF Presentation API Manifest](http://iiif.io/api/presentation/2.0/#manifest).

`location` is a string representing your image repository or institution. This will appear in the manifest listing interface so the user will know where the resource comes from.

It is important to note here that you may need to place the initialisation call inside of an "[onload](https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers/onload)" handler, such as [jQuery's](https://learn.jquery.com/using-jquery-core/document-ready/). This will cause Mirador to initialise only after the DOM (and in particular the DOM element whose `id` attribute value you pass into the configuration) has finished loading.

````javascript
$(function() {
  Mirador({
    // Your configuration here...
  }); 
});
````
## Common Recipes
The three most common configurations for Mirador are listed below. More advanced kinds of configuration, as well as smaller, more specific toggles, are covered in the following sections.
### Full-screen, Full-options
One of the most common configurations is a full-screen deployment with the default features activated. Little is needed to achieve this configuration, but examining its several parts and modifications is useful in understanding more complex configurations.
#### The Container
#### Adding Manifests
#### Specifying Which Manifests Will Be Open
#### Common Additional Configurations
When using the full-screen full-featured configuration, many deployers' next questions are: 
- How do I populate a Mirador instance dynamically?
- How do I enable Mirador's annotation feature?
- How do I save and share the current workspace of a Mirador instance?
- How do I open more than one window on load?
- How do I describe the layout of windows?

### Book Viewer
This configuration provides a minimal, zooming book reader, similar to the Internet Archive Bookreader. The instance is configured to show a specific book of the developer's choosing, displayed in a 2-page spread with a collapsible table of contents for navigation. This section also describes a number of other features the developer may wish to disable depending on the particular book reading experience desired. 
### Zen Mode (minimal interaction and options)
A very barebones version of the viewer can be created by turning off the top menubar and a number of the window-level options. Doing so prevents the user from opening other objects, spawning more workspace slots or windows, and closing the current window. For example:

![a "Zen Mode" configuration](https://cloud.githubusercontent.com/assets/145874/9024728/1c2aa308-3894-11e5-9f7f-e9af615df3ba.png)

The configuration and initialisation for this mode looks like this: 
```javascript
Mirador({
        "id": "viewer",
        "mainMenuSettings" : {
          'show' : false
        },
        "data": [
           {"manifestUri": "http://iiif/id/and/uri/of/your/manifest.json",
            "location": "My Repository"}
          // For a working example, try...
          // {"manifestUri": "http://dms-data.stanford.edu/data/manifests/Walters/qm670kv1873/manifest.json",
          //  "location": "Stanford University"}
        ],
        "windowObjects": [
              {"loadedManifest": "http://same/iiif/id/as/above/to/your/manifest.json",
                // For the example above:
                // "loadedManifest": "http://dms-data.stanford.edu/data/manifests/Walters/qm670kv1873/manifest.json",
               "layoutOptions": {
                  "close": false,
                  "slotRight": false,
                  "slotLeft": false,
                  "slotAbove": false,
                  "slotBelow": false
               }
             }
           ]
      });
```
## Describing Initial State
In many cases, you will want to control exactly what state Mirador will be in when it opens, such has having a certain number of windows already opened into a comparison layout. This section will walk through the different kinds of initial state you can specify through the configuration options.
### Opening onto the Object Listing Page
### Specifying Open Windows in the Workspace
### Describing Comparison Layouts
## Embedding
### iFrame
### Within the Same Page (Multiple Instances)
## Advanced
### Adding a Logo or Title to the Menu Bar 
### Setting Limits on User Interaction (Common Features to Turn On and Off)
### Controlling Mirador Dynamically
### Theming
### Adding Tools or Functionality
### Creating Modules
### Reacting to Internal Events