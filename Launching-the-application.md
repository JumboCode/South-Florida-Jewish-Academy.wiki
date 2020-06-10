Servers:
* API Backend: Heroku (Flask, Python)
* UI Frontend: Heroku (React, Javascript)

Services:
* Auth0
* Sendgrid
* Heroku Mongo

# Servers
## API Backend
* Use existing api-sfjaforms API backend
* Download repository from GitHub
* Run `deployBackend.sh` via `sh deployBackend.sh`
* Use a MongoDB instance from Heroku
* Set the following environment variables
  * `API_IDENTIFIER` = `https://api.sfjaadmin.org`
  * `AUTH0_DOMAIN` = `sfja.auth0.com`
  * `MONGODB_URI` = (this should be filled out by Heroku when you added MongoDB)
  * `SENDGRID_API_KEY` = (this should be retrieved from Sendgrid)

## UI Frontend
* Use existing sfjaforms UI frontend
* Download repository from GitHub
* Run `deployFrontend` via `sh deployFrontend.sh`

# Services
## Sendgrid
Make an account on Sendgrid. Configuring DNS would allow better email sending preferences so emails actually come from a SFJA domain, but do a 'Single Sender Verification' to get things minimally set up.

On the left-hand sidebar, click Settings -> API Keys and generate a new key. Copy this key to the API Backend environment variable (explained above)

## Auth0
Auth0 is used for user management.
### Adding Users
Add a user by going to the left sidebar -> Users & Roles -> Users. Click on the 'Create User' button. Here, fill out the user's email and enter a default password that they can change later. This backend way of making users is not ideal, but we disabled self-sign-up on the application to prevent unwanted authorization of the application by nefarious folk. Be sure to also set their permissions (see below)
### Deleting Users
Deleting users can be done by clicking the '...' at the end of a user's profile row and then clicking 'Delete'.
### Modifying Permissions
There are two hierarchies of users: regular and developer/admin. For _all_ users, set the following field, called `app_metadata`. Set this as follows:
Regular:
```
{
  "role": "user"
}
```
Developer:
```
{
  "role": "developer"
}
```
Admin:
```
{
  "role": "admin"
}
```

Be sure to click 'Save' when you are done.