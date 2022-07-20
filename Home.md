# Welcome to the GD Lists documentation!

## Note that the wiki is extremely unfinished!!

Here, you'll find out about:
* the inner workings of the site
* how to host your own instance

**Let's jump right into it!**

# File structure
The root directory contains all HTML files.

`images` contains all of the site's images

`js` and `php` contain all the code

`assets` contain all the CSS and font files

`parts` contain snippets of HTML code that get used throughout the site

# List structure
Lists are stored as a JSON with a very simple to understand structure.
```json
{
  [
    "listName": "Bloodbath",
    "creator": "Riot",
    "levelID": "10565740",
    "video": "twTw4fjT0ik",
    "color": "#ff0000",
    "difficulty": [10,1],
    "background": TBA
  ]
}
```
`listName` is the name of the level

`creator` is the level creator's username

`levelID` is the level's ID on the servers (value is a string)

`video` is the YouTube video ID (NOT the full link).

`color` is a HEX color of the level card's background

`difficulty` is an array consisting of the difficulty and rating (see below for explanation)

`background` will be added later
## Difficulty
`0` - NA

`1-5` - Easy-Insane

`6-10` - Easy-Extreme Demon

`11` - Auto 
## Rating
`0` - Unrated level

`1` - Featured level

`2` - Epic level


