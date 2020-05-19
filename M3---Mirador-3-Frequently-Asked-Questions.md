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

### Q: Where can I find a list of available plugins? How do I build a plugin?
See the [M3 Plugins wiki page](https://github.com/ProjectMirador/mirador/wiki/M3---Mirador-3-plugins).

### Q: How can I control the starting position and order of windows in Mirador 3?
To do this, you will need to specify unique identifiers for your starting windows, and a workspace layout.
Layout here is a binary tree structure that can be used to define the window layout. 
See: https://codesandbox.io/s/mirador-with-mosaic-workspace-configured-54jtk
```javascript
import Mirador from "mirador";

Mirador.viewer({
  id: "app",
  windows: [
    {
      id: "a",
      manifestId: "https://manifests.britishart.yale.edu/Osbornfa1"
    },
    {
      id: "b",
      manifestId: "https://manifests.britishart.yale.edu/Osbornfa1"
    },
    {
      id: "c",
      manifestId: "https://manifests.britishart.yale.edu/Osbornfa1"
    }
  ],
  workspace: {
    layout: {
      direction: "row",
      first: "a",
      second: {
        first: "b",
        second: "c",
        direction: "row"
      },
      splitPercentage: 33.33
    }
  }
});
```

### Q: How can I enable "Book" view for manifests that are not specified as paged?
Configure the Mirador `window` settings to remove the `behaviors` for the view type "Book".

See https://codesandbox.io/s/mirador-with-unrestricted-view-types-my9q8?file=/src/index.js:74-218