# Mirador 3 Frequently Asked Questions

### Q: When will a beta version of Mirador 3 be released? 
Several beta versions have already been released.

### Q: How do I install Mirador?
You can install Mirador a few different ways.

The easiest way:

Add the Mirador umd build to your page.

```html
<script src="https://unpkg.com/mirador@beta/dist/mirador.min.js"></script>
```

See [Embedding Mirador](https://github.com/ProjectMirador/mirador/wiki/M3-Embedding-in-Another-Environment#in-an-html-document-with-javascript) for more about how to use this.

Requires more dependencies:

Using [npm](https://npmjs.com) or [yarn](https://yarnpkg.com/).

```sh
$ npm install --save mirador@alpha
# or
$ yarn add mirador
```

Installing through a package manager can give you more flexibility for customization.

### Q: Where can I find all of the available configuration options?
They are conveniently located in one file. See: https://github.com/ProjectMirador/mirador/blob/master/src/config/settings.js

### Q: Where can I find a list of available plugins? How do I build a plugin?
See the [M3 Plugins wiki page](https://github.com/ProjectMirador/mirador/wiki/M3---Mirador-3-plugins).

### Q: How do I enable the elastic workspace by default?
You can setup your Mirador instance to use this by default in the config: https://codesandbox.io/s/mirador-elastic-workspace-qgcq0

```javascript
Mirador.viewer({
  id: "app",
  windows: [
    {
      manifestId:
        "https://iiif.bodleian.ox.ac.uk/iiif/manifest/e32a277e-91e2-4a6d-8ba6-cc4bad230410.json"
    }
  ],
  workspace: {
    type: "elastic"
  }
});
```

### Q: How can I control the starting position and order of windows in Mirador 3?
To do this, you will need to specify unique identifiers for your starting windows, and a workspace layout.
Layout here is a binary tree structure that can be used to define the window layout. 
See: https://codesandbox.io/s/mirador-with-mosaic-workspace-configured-54jtk
<details>
  <summary>Example</summary>

  ```javascript
  import Mirador from "mirador";
  
  Mirador.viewer({
    id: "app",
    windows: [
      {
        id: "a",
        manifestId:
          "https://media.ng-london.org.uk/iiif/000-04SP-0000/manifest.json"
      },
      {
        id: "b",
        manifestId:
          "https://media.ng-london.org.uk/iiif/000-0176-0000/manifest.json"
      },
      {
        id: "c",
        manifestId:
          "https://media.ng-london.org.uk/iiif/000-03UK-0000/manifest.json"
      },
      {
        id: "d",
        manifestId:
          "https://media.ng-london.org.uk/iiif/000-0BW4-0000/manifest.json"
      },
      {
        id: "e",
        manifestId: "https://manifests.britishart.yale.edu/manifest/54347"
      },
      {
        id: "f",
        manifestId:
          "https://media.ng-london.org.uk/iiif/000-05LR-0000/manifest.json"
      }
    ],
    workspace: {
      layout: {
        direction: "row",
        first: {
          first: "a",
          second: "d",
          direction: "column"
        },
        second: {
          first: {
            first: "b",
            second: "e",
            direction: "column"
          },
          second: {
            first: "c",
            second: "f",
            direction: "column"
          },
          direction: "row"
        },
        splitPercentage: 33.33
      }
    }
  });
  ```
</details>

### Q: How can I enable "Book" view for manifests that are not specified as paged?
Configure the Mirador `window` settings to remove the `behaviors` for the view type "Book".

See https://codesandbox.io/s/mirador-with-unrestricted-view-types-my9q8?file=/src/index.js:74-218

### Q: Is it possible to show search results directly, without the user typing in the search term?
Yes, initialize a `window` or a `window` config object with the `defaultSearchQuery`.

```javascript
var miradorInstance = Mirador.viewer({
  id: 'mirador',
  windows: [{
    loadedManifest: 'https://purl.stanford.edu/fg165hz3589/iiif/manifest',
    defaultSearchQuery: 'NSF'
  }],
})
```
An example is here: https://github.com/ProjectMirador/mirador/blob/8318004b3e45a6b0a3e72eb83378b3dc6c259727/__tests__/integration/mirador/contentsearch.html#L18

```
