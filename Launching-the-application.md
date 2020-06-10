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