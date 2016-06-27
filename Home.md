This is a work page to write down some ideas for this project.

# Input/Output

*Input:* All commands(urls) are under method POST. Each command will have it's own parameters and has descriptions below to describe such.

Common inputs to be expected on most commands are Domain, User-Domain, and UUID. Domain is your client id, User-Domain is the id where your users are registered, and UUID is a specific user key.

*Output:* All output is very simply with this structure:
```json
{
"Status": "",
"Reason": "",
"Code": 0,
"Results": {},
}
```

Status may be Success or Failure. Reason will describe the above if there is a description available. Code is an integer value that may be checked for quick reference as failures of a specific kind share a value and success is always zero. Finally, Results may contain additional information that comes from the command just ran; this is not a guarantee and in such cases Results are nil.

# Clients

A client is simply a strinnged id. For general use, grab the generated id. This will ensure a unique and non-guessable key into all of your records. This is, for this project, a Domain key.

## Get a new client id
To get a new id simply call the command(url): `/get new client`
If this command returns success, check results for a string that will serve as your Domain.

# Users

Users will have stored login information, this is keyed in another table separate from all other tables. You will also need a users-domain key for this. 

## Get a new User-Domain

Simply call the command `/create table user`, this command is always success and will return in Results a User-Domain key.

## Register a new User

The command `/insert into user` will handle all registration needs. This command expects a `User-Domain, First, Last, and UUID`. If any parameters are missing an error will raise for those parameters. If user already exists, a failure will return. Internal services, should they fail, may also throw errors. Otherwise success means that the user described by parameters are now in said User-Domain and may now log in.

## Delete a User

You may call the command `/drop from user` to delete a user. This command expects parameters `User-Domain and UUID`. Same errors as before. On success, that user no longer exists in this user domain and therefore cannot log in or out again.

# Records

Given a User-Domain and a Domain key, we can log in users whom have registered on User-Domain. 

## Check login status of user

The command `/select state from record` will return in Results if a user is logged in or not. Expected parameters are `Domain, User-Domain, UUID`. Returned in success are the strings 
```
User Logged In
User Not Logged In
```

Errors may be thrown for missing parameters or invalid users.

## Toggle login of user

To log users in or out you may use the command `/toggle state from record`. Same parameters as checking on state. Errors if parameters are missing or user does not exist. Internal services may throw an error as well. On success, will return identifying strings 
```
User is Logged In
User is Logged Out
```

## Get Record of logins

To return all records stored by your Domain, simply call the command `/select all from record`. This expects parameter `Domain`. Results are ordered by earliest time then UUID on ties. Results are a json struct list of UUID, Time in, Time out. Failure on missing parameter or if internal services throw an error.

## Get Current users, eg: Users not logged out.

To return any records that have not logged out, call the command `/select current from record`. Same parameters, results, and errors as before; just filtered for not logged out users.

## Empty your records.

To delete all stored records call the command `/drop table record`. Expects `Domain` parameter. Failure on internal services error, success if table is dropped.