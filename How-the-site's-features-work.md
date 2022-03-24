This is the most useful page in the wiki :).
# Fetching lists
# Uploading lists
# Editing lists
## Password check
## Loading list
## Deleting lists
# Viewing lists
## Homepage
At first, the onload function in `generator.js` changes the `<iframe>`'s source to `packs.html/?type=homepage`. This only happens, when `LIST_ID` is `-9` (to which it gets set at the top of `comment.js`). The homepage gets generated in `saves.js` using the `makeHomepage()` function.

The function uses `parts/homepage.html` as a template and with multiple calls of `generateList()` function fills it in.
## Drawing lists
## Adding collabs
## Adding to recently viewed
In the `generator.js`'s onload function, a cookie with an array of arrays with the list ID, list name, list creator, 1st level's color and current time get saved.
## Adding to favorites
## Pinning lists
Upon clicking the pin button, a cookie with an array of arrays with the list ID, list name, list creator, 1st level's color and current time gets. saved or deleted.