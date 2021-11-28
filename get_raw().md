Retreives *only* the text on a page without its metadata.
This is slightly faster than [get()](https://github.com/tlras/ettil/wiki/get()) and uses less bandwidth.

## Syntax
```
get_raw(pagename)
```

## Parameters
* *pagename* — The name of the page that you want to read.

## Return value
A string containing the current content of the page.