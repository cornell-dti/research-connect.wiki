# Components Hierarchy
These are the various building blocks of Research Connect. They are found in src/components. 

### [ApplicationList](https://github.com/cornell-dti/research-connect/tree/master/src/components/ApplicationList)
displays the applications to an opportunity that the professor posted, only used on outdated professor side, contains subcomponents structured in the same way as Opportunity (except Opportunity is done inside of OpportunityList)

### [AutoSuggest](https://github.com/cornell-dti/research-connect/tree/master/src/components/AutoSuggest)
TODO 

### [CourseSelect](https://github.com/cornell-dti/research-connect/tree/master/src/components/CourseSelect)
is a subcomponent used in creating an opportunity and student profile that allows user to type their courses into an input and then adds them to a list 

### [DashboardAction](https://github.com/cornell-dti/research-connect/tree/master/src/components/DashboardAction)
currently used for outdated professor dashboard, redirects user to different pages

### [Detail](https://github.com/cornell-dti/research-connect/tree/master/src/components/Detail)
contains subcomponents for different details of posting an opportunity, similar to Filter

### [EmailDialog](https://github.com/cornell-dti/research-connect/tree/master/src/components/EmailDialog)
TODO

### [Error](https://github.com/cornell-dti/research-connect/tree/master/src/components/Error)
the 404 page

### [Faculty](https://github.com/cornell-dti/research-connect/tree/master/src/components/Faculty)
contains subcomponents for generating a list of faculty, all similar to Opportunity
* RichTextEditor, embedded emailing

### [Filter](https://github.com/cornell-dti/research-connect/tree/master/src/components/Filter)
contains subcomponents each responsible for a different filter, below (except Filter) are wrappers for Filter and require a function that lifts the state up
* CompensationFilter
* CSAreasFilter
* GPAFilter
* SchoolYearFilter
* StartDateFilter
* Filter, can generate filters that allow one choice (radio) or multiple choices (checkbox) at a time
    * filterType: string, this is variable name in the parent state's associated with that filter, generic object
    * label: string, label for the filter, ie. "School Year"
    * updateFilterOption: func, lifts the state up
    * choices: object, contains all the choices in an association list, (key, value) where key is what is sent to the database, value is what the user sees, this is necessary because we don't want to send "Cloud Computing and/or Distributed systems" to the backend, instead we send "cc" (these are stored in Utils)
    * type: string, determines generation method 

### [Footer](https://github.com/cornell-dti/research-connect/tree/master/src/components/Footer) 
the footer content and styling on all pages

### [LandingPage](https://github.com/cornell-dti/research-connect/tree/master/src/components/LandingPage)
contains the subcomponent for the search bar

### [Navbars](https://github.com/cornell-dti/research-connect/tree/master/src/components/Navbars)
responsible for generating the navbar (contains subcomponents):
* GuestNavbar for those not logged in
* StudentNavbar for students logged in
* ProfessorNavbar for the professors logged in
* VariableNavbar that returns one of the above given a role, and the current page (so navbar item corresponding to the current page is highlighted)

### [Opportunity](https://github.com/cornell-dti/research-connect/tree/master/src/components/Opportunity) 
contains subcomponents for generating a list of opportunities
* OpportunityBox, wrapper for OpportunityList, retrieves data from database
    * filteredOptions, searching for use below
* OpportunityList, filters out opportunities that don't match the requirements and generates those that do
    * data, information from the database
    * filteredOptions, user's filters
    * searching, user's searches
* Opportunity, formats the information for a single item in the list
    * updateStar: func, starred: bool, opId: int, necessary for starring functionality (refer below)
    * prereqsMatch
    * opens
    * closes
    * title
    * projectDescription
    * undergradTasks

### [OpportunitySelect](https://github.com/cornell-dti/research-connect/tree/master/src/components/OpportunitySelect)
isn't currently being used (it might have been used before to redirect you to the opportunity's page)

### [Star](https://github.com/cornell-dti/research-connect/tree/master/src/components/Star)
responsible for clicking functionality/updating color of star to reflect the user’s actions, ie. if the star is grey, and the user clicks it, the star turns yellow and the database stores that the user has starred said item, requires a parent function that updates the database
* prop requirements:
    * starred: bool, indicating whether the star is yellow or grey
    * update: func, lifts the state up and updates the database

### [StarredItems](https://github.com/cornell-dti/research-connect/tree/master/src/components/StarredItems)
generates only starred opportunities/faculty and a display containing a redirect to a page with those items
* prop requirements:
    * type: string, "opportunity" or "faculty"
    * limit: number, #of items to display
    * label: string, ex. "Your Saved Opportunities" what to display above the starred items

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
