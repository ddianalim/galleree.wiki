# Technical
## Models
- User
- Timeline (has all posts)
- Project (post) - title, photo, description, _date_
## Views
- Search (searches title/description)
- Timeline view of projects or all projects view
- Account settings ​

## Routes
- User
  - GET `../user/:user_id`
  - PUT/POST? `../user/:user_id`
  or
  - `../:user_id`
- Search
  - GET `../search?term="testing"`
- Settings
  - GET `../user/:user_id/settings`
  - POST `..user/:user_id/settings`

## Other
- Mongodb --> mLab
- Express
- Bootstrap? ​

# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]

- Basic Server Setup
  - Basic post function works (title, image, description)
- Set up routes
- Display posts on account
- Login/logout function
- Authenticate separate accounts feature ​

## Week 5 - Finish Features
[List of tasks to complete the implementation of features]

- Home page (basic landing page)
- Show post view
- Date feature for post! (calendar?)

#### Extra:
- Search feature
- Account settings?
- Share feature ​

## Week 6 - Polish
[List of tasks needed to polish and launch on a live server]

- Fix colors of everything to Theme colors
- Pick out logo, colors!
- Try to break website to find bugs!
- Format forms and posts (centered)
- Media Query/breakpoints

#### Extra:
- Timeline view of all posts