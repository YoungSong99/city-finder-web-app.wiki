# API Documentation

## Base URL
```
http://localhost:3000
```

## Authentication
Method: Authentication is handled via Devise. Users must be logged in to access certain endpoints.

## Endpoints

### Static Pages
* Displays the home page.
```
GET /
```

* Displays the about page.
```
GET /about - About Page
```

* Displays a map of cities.(Mobile only)
```
GET /city-map - City Map Page
```

### Cities
* Retrieves detailed information about a city.
```
 GET /cities/:id - Show City
```
Parameters: 
id (required): City ID.

* Searches for cities by name.
```
GET /cities/name - Find City by Name
```
Parameters:
name (query parameter, required): City name.

* Submits a review for a city.
```
POST /cities/:city_id/reviews - Create Review for a City
```
Parameters:
city_id (required): City ID.
review (body parameter, required): Review content.

* Retrieves all reviews for a city.
```
GET /cities/:city_id/reviews - List Reviews for a City
```
Parameters:
city_id (required): City ID.


### Comparison
* Displays a page to compare cities.
```
GET /compare-cities - Compare Cities
```

* Exports city comparison data 
```
GET /compare-cities/export - Export Comparison
```
Response Format: csv format.

### Find
* Filter cities based on convenience factor
```
GET /find/filter
PUT /find/filter
```
* Rank cities based on user's priorities
```
GET /find/rank
PUT /find/rank
```


### Favorite Cities
* Retrieves a list of user's favorite cities.
```
GET /favorite_cities - List Favorite Cities
```
* Adds a city to favorites.
```
POST /favorite_cities/:id - Add Favorite City
```
Parameters:
city_id (required): City ID.
Response Format: JSON

* Removes a city from favorites.
```
DELETE /favorite_cities/:id - Remove Favorite City
```
Parameters:
id (required): Favorite city ID.
Response Format: JSON


### Contacts
* Displays the contact form.
```
GET /contact - Contact Form
```
* Submits contact form data.
```
POST /contact - Submit Contact Form
```
Parameters:
name (required): Contact's name.
email (required): Contact's email.
message (required): Message content.
category (required): Reason of contact (Suggestion, Error, Data Issue)

### Error Pages
Displays a 404 error page.
```
GET /404 - 404 Not Found
```
Displays a 500 error page.
```
GET /500 - 500 Internal Server Error
```