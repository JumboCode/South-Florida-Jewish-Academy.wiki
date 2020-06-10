## Auth0
Auth0 is used for user management.
### Adding Users
Add a user by going to the left sidebar -> Users & Roles -> Users. Click on the 'Create User' button. Here, fill out the user's email and enter a default password that they can change later. This backend way of making users is not ideal, but we disabled self-sign-up on the application to prevent unwanted authorization of the application by nefarious folk. Be sure to also set their permissions (see below). We recommend having users click 'forgot password' to reset their passwords after to maintain high security.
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