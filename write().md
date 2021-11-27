The `write()` function will write the provided content to the page.

## Syntax
```
write(pagename, content) OR
write(pagename, content, conflict)
```

## Parameters
* *pagename* — The name of the page that you want to edit.
* *content* — A string containing what you want to page to be.
* *conflict* — The timestamp of when the page was last retrieved.
               If provided, it will raise a ConflictError if the page has been updated since then to prevent overwriting new edits.

## Return value
The timestamp that the edit is recorded as having on the server.
Can be used for calculating latency or passing as the conflict parameter to a later `write()` call. 

***Warning**: The ETT API prohibits you from writing content to a page if it is identical to what it already contains. If this condition occurs, write() will raise an UnmodifiedError.*