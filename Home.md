# main.js


The website navigation handled in the main file, leveraging functions from the **pages** module for data rendering. Two additional functions from the Utilities were imported to streamline title cleanup and validate whether the URL represents a positive integer for pagination.


### `handleNavigation()`

1. To emulate the experience of navigating to a new page when users click on an element linking to a different section, the scroll position is reset using window.scrollTo(0, 0).

2. The navigation between distinct pages was facilitated using window.location.hash. To establish a hierarchical structure in the navigation, the elements of the URL were segmented by "/" through parsing.

 ` if (query && (module === HOME || module === ERROR)) {`
    `window.location.hash = BASE + HOME;`
  `}` 

This example illustrates the navigation process between various pages.

3. A switch case statement was implemented to handle the rendering of different pages, with each module responsible for its respective page. For instance, the home page module (**home.js**) is designed to fetch and render all relevant data when invoked.

### `handleSearch()`

The search input value, entered by users in the search section, is retrieved using the jQuery method val(). Additionally, the cleanUpTitle() function from the `url.js` module is employed to enhance URL user-friendliness. This function replaces spaces with hyphens, ensuring a coherent representation in the URL. For example, if users input "tom hanks" in the search section, the corresponding URL will reflect this as "tom-hanks".

## ### Add Event Listeners

1- `$("#nav-search").on("submit", handleSearch);`

An event listener for the form was integrated using the handleSearch() function. Consequently, when users click the search button or press enter, they are redirected to the search results page.


2 - `$(window).on("hashchange", handleNavigation);`

The handleNavigation() function is invoked upon any change in the hash. This ensures that the page is re-rendered to reflect the updated state.
