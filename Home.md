# main.js

I navigated the pages of the website in the main file. I imported functions from the pages to render the data and two other function from Utilities just to clean up the title and to check if the URL is positive integer number for the pagination.


### `handleNavigation()`

1. When users click on a element that connects to a new page, to give the feeling of a new page for the users I reset the scroll position with `window.scrollTo(0, 0)`. 

2. I used `window.location.hash` to navigate the URL. I split the elements of the URL with "/". 

 ` if (query && (module === HOME || module === ERROR)) {`
    `window.location.hash = BASE + HOME;`
  `}` 
In this example, we can see how the URL is structured.

3. I made a switch case statement where each module will render the current page. So if the module is the home page, it will render all the data from the home.js module.

### `handleSearch()`

