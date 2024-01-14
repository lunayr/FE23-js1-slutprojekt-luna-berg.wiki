# Pages
This section contains all different modules that is currently present in the application.

## Media Pages
These are the primary pages that represent a single media, the content may vary depending on the media type.

The structure of the pages below follows a common strategy. The page loads all the data that is required from TMDB, and then parses that data through UI components and creates the page depending on the resulting data. Each page removes the content of "root" element in the beginning of the render.

Going into detail for each page is not necessary as all of them have the same structure, but some inconsistencies and remarks will be given below.

### Single Person Page (person.js)
One interesting part in loading the person information is the credits part, where the credit (the work they have gotten credit for) is only present in search results for (TMDB). For this reason, the credit information is fetched through the search results, which resulted in a solution that doesn't fit with rest of the application.

Another interesting point with the person information is that it is lacking a backdrop image, therefore the profile picture is used twice both for the background and the card image.

### Single Movie Page (movie.js)
There isn't anything special about this page that differentiates it from the others. One interesting choice that has been made was to sort the cast list for the movie by popularity and only show top 4 names, which are also linked to their respective inner pages. 

### Single TV Show Page (tv.js)
As above, there is nothing special about this page. The recommendations are fetched through the TMDB API endpoint, and then shown as a grid below the main content. Depending on whether there are recommendations or not, the containers are removed to create a seamless design shift to the footer.

## Utility Pages
These pages doesn't represent any media type. Just there to provide a utility.

### Search Results Page (search.js)
Instead of splitting the search results into their own categories, all the media types are combined into one single search that can show them all at once. This is due to TMDB's multi search capability. 

A pagination on top and below of the search results are shown to make it easy for users to navigate between pages. The choice to make the pagination both below and above was a decision made for sake of accessibility on smaller screens and usability concerns.

### Error Page (error.js)
A default error page that serves in case of discontinued service or any other issue that the application might throw.