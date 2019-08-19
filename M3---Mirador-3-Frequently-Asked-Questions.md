# Mirador 3 Frequently Asked Questions

### Q: When will a beta version of Mirador 3 be released? 
There is no currently scheduled release date. You can track current progress towards a beta release in the [3.0 milestone](https://github.com/ProjectMirador/mirador/milestone/31). 

### Q: How do I install Mirador?
You can install Mirador a few different ways.

The easiest way:

Add the Mirador umd build to your page.

```html
<script src="https://unpkg.com/mirador@alpha/dist/mirador.min.js"></script>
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