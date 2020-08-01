Welcome to the snippets-plus wiki!

Here you can find technical details on how snippets work (as envisioned by this package), as well as documentation for the various service APIs this package supports.


# FAQ

## What are snippets?

Snippets are tools to make writing common text easier. When triggered, they expand into a predefined block of text with support for cycling the cursor through specific locations.


## Can you give me an example?

Suppose you write a lot of for-loops in JavaScript. You might want to define the following snippet in your `snippets.cson` file
```
'.source.js':
  'For loop':
    'prefix': 'loop'
    'body': """
    for (let ${1:i} = 0; ${1:i} < $2; ${1:i}++) {
    \t$0
    }
    """
```

Now inside of a JS file you can type `loop` and press <kbd>tab</kbd> to delete `loop` and replace it with the following
```
for (let i = 0; i < ; i++) {
  
}
```
Additionally, each `i` will be selected so you can rename the loop variable just by typing. When you have picked a name, pressing <kbd>tab</kbd> again will cycle the cursor(s) to the next tab stop(s), in this case the `$2` after the `<` inside the loop condition. Once you've finished the loop condition, pressing <kbd>tab</kbd> one last time will move the cursor to the first line inside the for loop, already indented appropriately, and the snippet expansion mode will end.

You can do much more with snippets, see the syntax and other guides for a much more in depth description.


## What's the difference between snippets and autocomplete?

Autocomplete is what provides the popup list of suggestions as you type. Snippets do not show this list, instead relying on _prefixes_ to trigger expansion. When you trigger a snippet expansion, it will look for the longest matching prefix behind the cursor, delete it, and insert the corresponding snippet.

The line is a little blurry though. Autocomplete supports the completion being a snippet. Under the hood it transfers control over to the snippet providing package (like this one). There is also `autocomplete-snippets`, which takes snippets and displays them in that autocomplete popup I just said had nothing to do with snippets. The important relations are as follows:
- If you disable autocomplete (e.g., `autocomplete-plus`) you will not get the popup box but you can still type a snippet prefix and expand it (using the <kbd>tab</kbd> key by default).
- If you disable snippets (e.g., `snippets` and `snippets-plus`) you still get the popup display, but snippet expansions will be expanded as plain text instead and you will not see snippets in the popup.
- If you disable `autocomplete-snippets` you still get the autocomplete popup and snippets still work, but snippets will not be shown in the popup.