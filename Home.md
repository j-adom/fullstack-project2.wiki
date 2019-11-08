Welcome to the fullstack-project2 wiki!

# Project outline
* User loads site with how to information
* User inputs their name, creating a table with their name as the unique identifier for their search history
* User selects destination city from dropdown
- Currently departure city is fixed
* User inputs departure date and return date
* When the user submits their search the app pulls flight results from Skyscanner API and hotel results from Booking API
* Server retrieves API results, selects the lowest price results from each, and inputs a row into their table with the results
* The server then sends the table data back to the browser
* Each additional search adds a line to the user's table
