# Wiki-Map

## Description

A web app that allows users to collaboratively create maps which list multiple "points". For example: "Best Places to Eat Around Town" or "Locations of Movie Scenes".

Requirements:
- users can see a list of the available maps
- users can view a map
- a map can contain many points
- each point can have: a title, description, and image
- authenticated users can create maps
- authenticated users can modify maps (add, edit, remove points)
- users can favourite a map
- users have profiles, indicating their favourite maps and maps they've contributed to
- use http://leafletjs.com/ or https://developers.google.com/maps/

## User Stories & Scenarios

|                     User Story                        |                    Scenario                                  |
|:------------------------------------------------------|:------------------------------------------------------------ |
| As a user,<br>I should be able to see a list of maps,<br>because I should be able to see what maps are available. | **Home page**- Maps displayed as cards with thumbnail and title as list of maps |
| As a user,<br>I should be able to see a map,<br>because I should be able to view all the marked points of interest. | **Map Page**- When user clicks a map, they should be redirected to a single map page which displays its points. |
| As a user,<br>I should be able to click/hover a pin on a map to view the details regarding that pin,<br>because I should be able to learn information about a point of interest. | **Map Page**- When user clicks a pointer/pin on a map, they are shown details regarding the pin. |
| As an authenticated user,<br>I should be able to create a map,<br>because I want to collaborate with others on a specific hobby/interest. | Once authenticated, user is able to click create map button and is redirected to create map page.<br>**Create Map Page** (Only Authenticated) will display a form for user to create a page. |
| As an authenticated user,<br>I should be able to add/edit/delete points on a map,<br>because I should be able to change decisions on points I've contributed to. | Once authenticated, user clicks my profile button and is redirected to personal profile page. <br>**Profile Page** (Only Authenticated) displays user-related information and allows them to edit preferences on their maps. |
| As a authenticated user,<br>I should have a profile with favourite and contributed maps<br>because I should have a personalized experience. | Once authenticated, user clicks profile button redirecting to profile page.<br>**Profile Page** (Only Authenticated) should display user-related maps (favourites and contributions). |

## Website Layout

Pages:
1. Home Page- View Maps
2. Login Page- Login for registered users
3. Register Page - Sign up to be a new user
4. Map Page- Display map and pins for a single user
5. Profile Page- Displays user information and queries user-related maps (Authenticated users only)
6. Create Map Page- Form to create a post request to add a new map (Authenticated users only)

## Stretch 

Search feature - user can search for a map

Filter Feature - Filter maps based on certain criteria