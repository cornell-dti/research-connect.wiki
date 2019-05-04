# Components Hierarchy
These are the various building blocks of Research Connect. They are found in src/components. 

### [ApplicationList](https://github.com/cornell-dti/research-connect/tree/master/src/components/ApplicationList)

### [AutoSuggest](https://github.com/cornell-dti/research-connect/tree/master/src/components/AutoSuggest) 

### [CourseSelect](https://github.com/cornell-dti/research-connect/tree/master/src/components/CourseSelect)

### [DashboardAction](https://github.com/cornell-dti/research-connect/tree/master/src/components/DashboardAction)

### [EmailDialog](https://github.com/cornell-dti/research-connect/tree/master/src/components/EmailDialog) 

### [Error](https://github.com/cornell-dti/research-connect/tree/master/src/components/Error) 

### [Faculty](https://github.com/cornell-dti/research-connect/tree/master/src/components/Faculty)

### [Filter](https://github.com/cornell-dti/research-connect/tree/master/src/components/Filter)

### [Footer](https://github.com/cornell-dti/research-connect/tree/master/src/components/Footer) 
* The footer content and styling found on all pages of the website. 

### [LandingPage](https://github.com/cornell-dti/research-connect/tree/master/src/components/LandingPage)

### [Navbars](https://github.com/cornell-dti/research-connect/tree/master/src/components/Navbars)
* Responsible for generating the navbars used on the website. There are three sub-components: the guestNavbar for those not logged in, studentNavbar for students logged in, and professorNavbar, for the professors logged in. 

### [Opportunity](https://github.com/cornell-dti/research-connect/tree/master/src/components/Opportunity) 

### [OpportunitySelect](https://github.com/cornell-dti/research-connect/tree/master/src/components/OpportunitySelect)

### [Star](https://github.com/cornell-dti/research-connect/tree/master/src/components/Star)
* responsible for clicking functionality/updating color of star to reflect the user’s actions, ie. if the star is grey, and the user clicks it, the star turns yellow and the database stores that the user has starred said item, requires a parent function that updates the database

### [StarredItems](https://github.com/cornell-dti/research-connect/tree/master/src/components/StarredItems)
* generates only starred opportunities/faculty and if applicable, a display containing a redirect to a page of just those items

### [Utils.js](https://github.com/cornell-dti/research-connect/blob/master/src/components/Utils.js) 
various functions used across the app. 
* dateIsBetween(date, lowerbound, upperbound): Returns true if date is greater than or equal to the lowerbound and less t han or equal to the upperbound. Requires date, lowerbound, upperbound to be of the same type.
* gradStringtoYear(gradString) -> Takes string gradString and converts that into the graduation year. 
* gradYearToGrade(gradYear) -> Takes number gradYear and returns “freshman”, “sophomore”, “junior”, or “senior” depending on how close gradYear is in relation to the current year. Requires gradYear to be a number between the current year and 4+the current year. 
* gradYearToString(gradYear) -> Same as gradYearToGrade, but returns the grades with the first letter capitalized. 
* convertDate(dateString) -> Converts a date object dateString into a month, date, and year string concatenated
* capitalizeFirstLetter(string) -> returns string, but with the first letter capitalized
* handleTokenError(error) -> Takes care of the response and checking for errors specifically due to outdated tokens. If there is a session error, it'll sign them out, redirect them to the index page, and return true. Otherwise will return false and do nothing so you can handle the other errors.
* getParameterByName(name, url): Gets query parameter from url.
* getCompensation, getCSAreas, getYears -> Returns a key value pair of all of the different filter options (filter option in the name of the function) 
* updateSingleChoiceFilter(filterName, option) -> updates the state of that filter
* updateMultipleChoiceFilter(filterName, option) -> either returns the updated state, or the updated state with the filter options also being updated
