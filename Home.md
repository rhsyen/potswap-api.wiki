# PotSwap
This RESTful API provides all the business logic and functionality for Pot Swap. PotSwap is an online trading place for anyone with unused kitchen cookware in good condition. Instead of letting that old cast iron pot or juicer gather dust, start a PotSwap with someone to trade it for something that you would use!

## API
### GET /api/users/
Authenticate an existing user
### POST /api/users/
Register a new user account
### PUT /api/users/
Update a user's account/personal details
### DELETE /api/users
Permanently delete a user's account

### GET /api/items
Retrieve all items from all users. Paginated and queryable.
### GET /api/items/{userid}
Retrieve all items listed by a user
### POST /api/items
Create a new item for a user
### PUT /api/items/{itemid}
Update details for a specific item that the user owns

##  Other ideas
/api/swaps may contain messages
/api/messages
