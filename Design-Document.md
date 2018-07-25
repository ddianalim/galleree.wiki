# Galleree
Galleree is a website where users can upload their projects into an online portfolio. Users can view their projects in an organized timeline and add a title, picture and description to each post.
​
## Audience
Any individuals who have a lot of projects that they want to display/store in an organized way. This mainly includes students or parents of young children who create a lot of content but don't have the physical space to store it.

## Experience
A user opens the web app and navigates to their account from the home screen. On their account page, they will see all of their projects in their profile. When the user clicks on a specific project, they are taken to a new page with the details of the project (title, picture, description, date) and have the option to share it. If the user wants to add a new project, they can click on the large + button which brings them to a new page where they will fill out a form with the necessary data/information/content of the new project.
​
# Technical
## Models
- User
- Project (post)
  - title
  - photo
  - description
#### Extra
  - date
  - multiple images

## Views
- Home page (simple landing page)
- Login/Sign Up
- Account (displays all of their projects)
- Single Post

#### Extra:
- Search (searches title/description)
- Timeline view of projects or all projects view
- Account settings
- Username displayed next to Login/logout
​
## Routes
- Index/Home
  - GET `/`

- Login
  - POST `../login`
- Sign Up
  - POST `../users/new`

- User
  - GET `../user/:user_id`
  - PUT/POST? `../user/:user_id`

- Post (project)
  - GET `../user/:user_id/posts/:post_id`
  - POST `../user/:user_id/posts/:post_id`

#### Extra:
- Search
  - GET `../search?term="testing"`
- Settings
  - GET `../user/:user_id/settings`
  - POST `..user/:user_id/settings`

## Other
- Mongodb --> mLab
- Express
- Bootstrap?
- S3 bucket AWS
​
# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Basic Server Setup
  - Basic post function works (title, image, description)
- Set up routes
- Display posts on account
- Login/logout function 
- Authenticate separate accounts feature

####Extra:
- Username displayed next to Login/logout
- Editable posts!!
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- Home page (basic landing page)
- Show post view
- Date feature for post! (calendar?)
- Start on formatting!!! CSS :)

#### Extra: 
- Search feature
- Account settings?
- Share feature
​
## Week 6 - Polish
[List of tasks needed to polish and launch on a live server]
- Fix colors of everything to Theme colors
  - Pick out logo, colors!
- Try to break website to find bugs!
- Format forms and posts (centered)
- Media Query/breakpoints 
#### Extra: 
- Timeline view of all posts