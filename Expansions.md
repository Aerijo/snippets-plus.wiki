See [the syntax page](https://github.com/Aerijo/snippets-plus/wiki/Syntax) for how to write snippet bodies. This page goes into technical details about how the inserted tab stops behave when editing text, cycling between groups, expanding nested snippets, etc.

- [Expansions](#expansions)
  - [Snippets mode](#snippets-mode)
  - [Tab stop movement](#tab-stop-movement)
  - [Tab stop group cycling](#tab-stop-group-cycling)
  - [Nested snippets](#nested-snippets)
  - [Nested tab stops](#nested-tab-stops)
  - [Undo / redo](#undo--redo)

# Expansions

## Snippets mode

'Snippets mode' refers to the state the editor is in when there is an active expansion. An active expansion is one where you can still cycle through tab stops. To help with recognising when you are in snippets mode, an indicator appears on the status bar when it is active. The tab stops with content are also coloured when in snippets mode.

Snippets mode is entered when expanding a snippet with tab stops. If a snippet does not have tab stops, or they are all `$0` stops, then the snippet body is inserted directly and snippets mode is never entered.

When entered, the mode is broken when a cursor is unexpectedly destroyed or is outside of the range of any active tab stops when the text is changed. This is to allow collaborative editing with Teletype. With this design buffer changes from other users will rarely break your snippet mode. It can still break if you are moving your cursor outside an active tab stop when other type though. 
  - The preferable solution is to link text changes to cursors, and only break the mode if a text change belongs to a cursor that is out of bounds. Cursors do not have an 'on did type' observable though, so it will need more planning and testing before being implemented. It would not be perfect (others could edit text right where your cursor happened to be, there are commands to delete text around the cursor, etc.), but it might be good enough.

Only breaking when text changes (not just moving the cursor out of bounds) also allows you to make and recover from mistakes in moving the cursor without breaking everything.

 
## Tab stop movement

Tab stop movement has some simple cases, and a lot of complex cases. The simple cases are
- Change ends before start of tab stop: push the entire tab stop.
- Change starts after end of tab stop: ignore.
- Change starts and ends entirely within tab stop: grow with change.

The complex cases are (at least)
- Change is an insertion on the same point as the end of the tab stop
  - Behaviour depends on if the stop is active. Active stops grow with the change; this is the expected behaviour when typing. Inactive stops ignore it. Consider `${1:foo}$2` as for why; typing in `$2` should not expand the `$1` group to cover what you typed.
- TODO (after deferring to Atom Markers, progress in this area was put on hold).

Right now the behaviour is as above, and defers to the Atom Marker implementation in uncovered cases.

The goal with whatever behaviour is settled on is for the tab stop 'hierarchy' to remain consistent with how it was originally. For example, if you had `$1${2:$4}$3` and started typing on `$4`, then 
- `$4` would grow with the text
- `$2` would grow to contain `$4`
- the end of `$1` would never be greater than the start of `$2` and 
- the start of `$3` would never be less than the end of `$2`.


## Tab stop group cycling

Cycling will remove all existing selections in the editor (cursors are treated as 0 width selections) and place them on the new active tab stops. Any transformations on the previously active tab stops will also be applied at this moment.
- TODO: In order to allow cycling to be non-destructive, transformations should only be applied
  - The first time a tab stop is cycled past
  - Only after the stop is changed on subsequent cycles

There is also an issue of tab stops getting out of sync, making transformations ambiguous (which stop holds the 'actual' contents for that group?). As transforming tab stops are treated as regular ones while active, this can be resolved just by using the text of the particular tab stop instance for its transformation. This choice makes it harder to add live transformation support (which the original `snippets` package has), but for now live transformation will not be considered when making decisions. It can be revisited later, and some system to pick a representative stop could be implemented.


## Nested snippets

Nested snippets are not currently supported, but they were kept in mind when designing the package. The semantics would be to merge the 


## Nested tab stops

There's a whole can of worms with nesting tab stops of the same group within each other. The simplest solution is to disallow it. However, there may still be a reasonable way of supporting it.

Similarly, tab stops of the same group at the same point (e.g., `$1$1`) don't behave properly yet. This is because cursors are used to add text, but cursors are merged when placed on the same point. The solution would involve associating changes to cursors, and replicating text for any tab stops on the same point.


## Undo / redo

No effort has been made yet to work with the undo history. Undo will probably not work well with transformations, tab stops locations will probably be incorrect, and the active tab stop index won't be corrected.