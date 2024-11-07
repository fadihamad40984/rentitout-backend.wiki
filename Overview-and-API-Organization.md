general overview about project and technologies and the API structure. 


* ### **project Goal:** 
  The purpose of this project is to create RESTful API for managing peer to peer rentals 
  platform of cars between ,The goal is to create a circular economy that encourages 
  sharing and reduces the need for people to purchase cars they only need occasionally 
  for a specific period of time.

* ### **Technologies:**
  at this project we uses [**Node.js**](https://nodejs.org/docs/latest/api/) framework to write backend codes and we 
  use [**mysql.db**](https://www.w3schools.com/mysql/default.asp) to store and retrieve data and additionally we make a simple UI 
  frontend design using [**flutter**](https://docs.flutter.dev/?ref=itsfoss.com&gad_source=1&gclid=Cj0KCQjwvpy5BhDTARIsAHSilymKzUGYqhZgYas0NjtpBbeoiYgPSsRoFsBYg3gzrnvahFrikB7qjYIaAgZBEALw_wcB&gclsrc=aw.ds) framework.

![ICONS](https://github.com/fadihamad40984/rentitout-backend/blob/dev-malik3/wikiimages%20(2)/maxresdefault.jpg)


* ### **API Structure:**
  | API name | method | comment |
  | ---| --- | --- |
  | [Register_new_user](https://github.com/fadihamad40984/rentitout-backend/wiki/Register_new_user)  | POST | to add new user  |
  | [Verify Email](https://github.com/MalikTAli/furniture-store/wiki/Verify-Email) | POST | verify user email when signup |
  | [Login](https://github.com/fadihamad40984/rentitout-backend/wiki/Login) | POST | user sign in |
  | [Get user](https://github.com/fadihamad40984/rentitout-backend/wiki/Get-user) | GET |  return user |
  | [Update user](https://github.com/fadihamad40984/rentitout-backend/wiki/Update-user) | PUT | update user info(phone number)  |
  | [Create car](https://github.com/fadihamad40984/rentitout-backend/wiki/Create-car) | POST |  add new car to platform |
  | [Get all available cars](https://github.com/fadihamad40984/rentitout-backend/wiki/Get-all-available-cars) | GET  |  return all available cars |
  | [Get a car by its ID](https://github.com/fadihamad40984/rentitout-backend/wiki/Get-a-car-by-its-ID) | GET |  return a single car |
  | [Update a car](https://github.com/fadihamad40984/rentitout-backend/wiki/Update-a-car) |  PUT | update rent car price |
  | [Delete a car](https://github.com/fadihamad40984/rentitout-backend/wiki/Delete-a-car) | DELETE |  delete a specific car |
  | [Create a Rental](https://github.com/fadihamad40984/rentitout-backend/wiki/Create-a-Rental) | POST  |  add car to rental table  |
  | [Fetch Rentals by User](https://github.com/fadihamad40984/rentitout-backend/wiki/Fetch-Rentals-by-User) | GET  | return what user rent |
  | [Update Rental Status](https://github.com/fadihamad40984/rentitout-backend/wiki/Update-Rental-Status) | PATCH |  update rental status  |
  | [Make review](https://github.com/fadihamad40984/rentitout-backend/wiki/Make-review) | POST |  add feedback about rental |
  | [Add location](https://github.com/fadihamad40984/rentitout-backend/wiki/Add-location) | POST  | admin add new location to rent from it |
  | [Get locations](https://github.com/fadihamad40984/rentitout-backend/wiki/Get-locations) | GET  | return a specific location  |
  | [Get all reviews](https://github.com/fadihamad40984/rentitout-backend/wiki/Get-all-reviews) | GET |  return all review from users |
  | [Get all renter](https://github.com/fadihamad40984/rentitout-backend/wiki/Get-all-renter) |  GET | return all rentals from rental table |
  

* ### **Architecture:**
  this project looks like **MVC** Architecture were: 
  * **routers.js** files represent the **view** 
  * **controller.js** files represent the **controller**
  * **model.js** files represent the **model**