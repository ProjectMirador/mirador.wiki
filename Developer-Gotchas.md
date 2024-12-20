## Using lodash
Using lodash is perfectly acceptable in Mirador. Some of our dependencies already require it. One gotcha though is we need to import individual functions like this:

```javascript
import flatten from 'lodash/flatten';
```

This will keep our build smaller.