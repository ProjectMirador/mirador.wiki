# Configuring Mirador
Without much configuration, Mirador initialises with most of its features enabled by default. To create "stripped-down" views, features may be turned off or configured to behave differently through the initial configuration. Several of the more common configurations are described here. Mirador has three main configuration areas:
1. #### Manifest Listing
2. #### 
## Common Recipies
### Full-screen, Full-options
### Book Viewer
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
          // { "manifestUri": "http://dms-data.stanford.edu/data/manifests/Walters/qm670kv1873/manifest.json",                           "location": "Stanford University"}
        ],
        "windowObjects": [
              {
"loadedManifest": "http://same/iiif/id/as/above/to/your/manifest.json",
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
### Opening onto the Object Listing Page
### Specifying Open Windows in the Workspace
### Describing Comparison Layouts
## Embedding
## Advanced
### Adding a Logo or Title to the Menu Bar 
### Setting Limits on User Interaction (Common Features to Turn On and Off)
### Theming
### Adding Tools or Functionality
### Creating Modules
### Reacting to Internal Events