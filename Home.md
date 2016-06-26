This is a work page to write down some ideas for this project.

## Clients

A client is simply a strinnged id. For general use, grab the generated id. This will ensure a unique and non-guessable key into all of your records. This is, for this project, a Domain key.

## Users

Users will have stored login information, this is keyed in another table separate from all other tables. You will also need a users-domain key for this. 

## Records

Given a User-Domain and a Domain key, we can log in users whom have registered on User-Domain. 