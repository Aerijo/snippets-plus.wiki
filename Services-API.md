# Services API

This page describes the `snippets.resolver` service, as well as it's subcomponents `snippets.resolver.transform` and `snippets.resolver.variable`. You can provide whatever you like using the base service, or use the subservices to provide a specific kind of resolver more directly.

Regardless of which you use, any transform and variable providers you register will automatically be removed when your package is deactivated.


## `snippets.resolver` v0.0.0

The API for providing custom named transformation and variable evaluation. To use, add the method `provideSnippetsResolver` (or whatever name you prefer) to your package main module, and add following to your packages `package.json` file
```
"providedServices": {
  "snippets.resolver": {
    "versions": {
      "0.0.0": "provideSnippetsResolver"
    }
  }
},
```

This provider should return a single object. This object can have the following optional keys:
- `transformResolver` (see `snippets.resolver.transform`)
- `variableResolver` (see `snippets.resolver.variable`)


## `snippets.resolver.transform` v0.0.0
Use this to provide custom named transforms. These are transforms of the form `${1:/upcase}` inside of transformation replacement definitions.

This API takes an object of the following form:
- `priority`: A number indicating the priority of this resolver. The default resolver has a priority of `-1`. Resolvers with higher priority values are tried before those with lower.
- `resolver`: A function, or an object with a `resolve` method. Either will be called with 3 arguments:
  - `name`: The name of the named transform. E.g., if the backreference is `${1:/upcase}` then the name is `upcase`.
  - `input`: The string value of the capture group used in this transform.
  - `context`: See below.

If no resolver with higher priority has resolved the input, then this resolver will be called. There is no need to indicate the transform names it accepts; this can be determined dynamically in the call. This allows resolvers to decide whether they are case sensitive, and allows a crude form of passing arguments by using special names (e.g., `date__yycmmcdd` might be interpreted as a date formatted as `yy:mm:dd`.

If the resolver returns a string value, it is considered to have succeeded and the returned value will be used. Prefer to return `undefined` to indicate failure, as the possible return value kinds may be increased in future.

The third argument to the resolver is the snippet context object. This is not yet finialised, but the idea is it contains details about the context of the place and moment the snippet was expanded. Currently it has the following properties:
- `prefix`: The prefix this snippet was expanded with (may be `undefined` if no prefix was used)
- `editor`: The TextEditor this snippet was expanded in
- `indent`: The indent (string) of the line the snippet was expanded on. Note indentation is _not_ automatically applied to resolved values. Autoindent support may possibly be revisited in future (e.g., maybe support return an object with `value` and `autoIndent` properties).
- `cursor`: The Cursor used to expand this snippet. May be `undefined` if no cursor was used, and may be removed in future.
- `selectionRange`: The Range of the last selection before the snippet was expanded. Semantically it is intended to be used for `TM_SELECTED_TEXT`, so refer to TextMate for expected behaviour. It is possibly not implemented correctly yet.
- `start`: The start Point of the range of text that the snippet was inserted into.
- `time`: The time (`new Date()`) this snippet was expanded. Use this instead of `Date.now()` or similar to ensure all times are consistent.
Other properties should be considered private and subject to change / removal.

The default provider supports the following named transforms:
- `upcase`: Uppercases the input
- `downcase`: Lowercases the input

## `snippets.resolver.variable` v0.0.0

Use this to provide custom variables. Variables are evaluated upon snippet expansion. If you need to react to what the user typed, consider using a named transform resolver. 

This API takes an object of the following form:
- `priority`: A number indicating the priority of this resolver. The default resolver has a priority of `-1`. Resolvers with higher priority values are tried before those with lower.
- `resolver`: A function, or an object with a `resolve` method. Either will be called with 3 arguments:
  - `name`: The name of the variable. E.g., if the variable is `$FOO` then the name is `FOO`.
  - `context`: See the section under named transforms.

Priority and context are as in the named transform service.

The default provider supports the following variables:
- `TM_CURRENT_LINE`: The text of the line the snippet was expanded on. Currently removes the prefix if present, but the desired behaviour is to be consistent with TextMate (wanting TextMate consistency applies to all `TM_...` variables).
- `TM_CURRENT_WORD`: The word around the cursor the snippet is being inserted into, as defined by `Cursor::getCurrentWordBufferRange`.
- `TM_DIRECTORY`: The directory path of the editor being expanded into. Fails to resolve if the file is not saved to the filesystem.
- `TM_FILENAME`: The filename of the editor. Resolves to `untitled` if the editor is not named.
- `TM_FILENAME_BASE`: The filename of the editor, without the extension if it has one. Unnamed editor has same semantics as `TM_FILENAME`.
- `TM_FILEPATH`: The path of the editor, including the filename. Has same semantics as `TM_DIRECTORY` for editors not saved to the filesystem.
- `TM_LINE_INDEX`: The row index (0-based) the snippet was expanded on. Note this is constant; it does not change for multiline snippets.
- `TM_LINE_NUMBER`: The line number (1-based) the snippet was expanded on. Has same multiline semantics as `TM_LINE_INDEX`.
- `TM_SELECTED_TEXT`: The text in the latest selection of the editor.
- `CLIPBOARD`: The contents at the top of the clipboard.
- `CURRENT_YEAR`: The current year in long format (e.g., `2020`).
- `CURRENT_YEAR_SHORT`: The current year in 2-digit short format (e.g., `20`).
- `CURRENT_MONTH`: The current month as a 2-digit number (e.g., `07`).
- `CURRENT_MONTH_NAME`: The current month name (e.g., `February`).
- `CURRENT_MONTH_NAME_SHORT`: The shortened current month name (e.g., `Feb`).
- `CURRENT_DATE`: The day of the month as a 2-digit number (e.g., `31`).
- `CURRENT_DAY_NAME`: The name of the day (e.g., `Friday`).
- `CURRENT_DAY_NAME_SHORT`: The shortened name of the day (e.g., `Fri`).
- `CURRENT_HOUR`: The current hour in 24 hour time, with 2 digits (e.g., `22`).
- `CURRENT_MINUTE`: The current minute with 2 digits (e.g., `03`).
- `CURRENT_SECOND`: The current second with 2 digits (e.g., `09`).
- `CURRENT_SECONDS_UNIX`: The current time in seconds since the Unix epoch (e.g., `1596200526`).
- `BLOCK_COMMENT_START`: The starting block comment characters of the language at the start of the insertion range. Supports embedded grammars. If the characters are unknown (or don't exist), it is unresolved. Support for comment characters is manual right now, so many are missing.
- `BLOCK_COMMENT_END`: The end block comment characters. See `BLOCK_COMMENT_START` for semantic details.
- `LINE_COMMENT`: The line comment characters. See `BLOCK_COMMENT_START` for semantic details.

All default variables also have tests that can demonstrate expected behaviour. These tests should catch edge cases, so please make a PR to expand them if you can see something they might be missing.