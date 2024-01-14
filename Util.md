# Utilities

## mediaGrid.js
This utility module combines the stateless components and the data fetched from TMDB to display different types of media grid. A grid might have a type, whether to show only movies, tv shows or person, or can show all types at once.

Since all media types has different properties, mapMedia functionality parses all supported media types and returns the re-mapped objects to be displayed on the grid.

## sort.js

### sortCastByPopularity
Utility functions for Array.sort(), that sorts an list of objects where the objects have "popularity" as a property.

### sortCastByName
Utility functions for Array.sort(), that sorts an list of objects where the objects have "name" as a property.

## tmdb.js
This module has a single function that creates a fetch promise to TMDB, given any API endpoint as string. It will throw and error and take user to the error page in case of failed fetch requests. Or return an error object that can be used to display errors. Example uses of the function:
`tmbd("movies/popular")`
`tmdb("search/multi?query=" + person.name)`
`tmdb("tv/" + id + "/recommendations")`

## url.js
### cleanUpTitle
Given any string, the function will do the following:
- replace all & with "and".
- remove all other special charachters
- make the whole string lowercase
- replace all white space, with single white space (to remove double or more spaces)
- replace all white space , with dash "-"
The goal of the function is to be able to create a user friendly URL for any given media name. Example:
`Jackpot Island - Kumanthong Returns` becomes `jackpot-island-kumanthong-returns`

### getIdFromURL
Given any url string, fetch the id number which is on the end of the url. Example:
`jackpot-island-kumanthong-returns-1013665` gives `1013665`

### isPositiveInteger
This functionality has been provided from Stackoverflow but modified to fit with its intention.
The goal of the function is to check whether the given string is a positive integer.