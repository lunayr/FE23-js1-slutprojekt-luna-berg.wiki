# main.js

I navigated the pages of the website in the main file. I imported functions from the pages to render the data and two other function from Utilities just to clean up the title and to check if the URL is positive integer number for the pagination.


### `handleNavigation()`

1. When users click on a element that connects to a new page, to give the feeling of a new page for the users I reset the scroll position with `window.scrollTo(0, 0)`. 

2. I used `window.location.hash` to navigate between different pages. I split the elements of the URL with "/" to create hierarchy on the navigation.

 ` if (query && (module === HOME || module === ERROR)) {`
    `window.location.hash = BASE + HOME;`
  `}` 
In this example, we can see how I navigate between different pages.

3. I made a switch case statement where each module will render the current page. So if the module is the home page, it will fetch all the data and render it from the home.js module.

### `handleSearch()`

In order to get the value of the search input users write in the search section I used jQuery method `val()`. I also used `cleanUpTitle()` function from _**url.js**_ to make the URL user-friendly, so if the users write in the search section "tom hanks" the space will be replaced with "-" in the URL.

### Add Event Listeners

1- `$("#nav-search").on("submit", handleSearch);`

Using the `handleSearch()` function, I added an event listener to the form. So whenever the user will click on the search button or click enter, it will take them to the: 

`window.location.hash = BASE + SEARCH + "/" + cleanUpTitle(query) + "/1";`


2 - `$(window).on("hashchange", handleNavigation);`

Whenever there is a change in the hash I use handleNavigation() to re-render the page.
