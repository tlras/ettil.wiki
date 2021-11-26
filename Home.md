# Welcome to the ettil wiki!
Here you can find the full documentation on all of ettil's functions, datatypes, and exceptions.

## Functions
* get(page)
* get_raw(page)
* write(page, content, conflicts=False)

## Datatypes
* PageData

## Exceptions
* WriteError
* ConflictError (inherits from WriteError)
* UnmodifiedError (inherits from WriteError)