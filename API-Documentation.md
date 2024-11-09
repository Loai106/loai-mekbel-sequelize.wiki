# API Documentation

# User



## GET /api/users 
fetch all users

## POST /api/users 
create new user
### Request Body:
* `username` (string): The name of the user.
* `email` (string): The email of the user.
* `password` (string): The password of the user.
### Example Request:
`
{
  "username": "John Doe",
  "email": "john.doe@example.com",
  "password": "password123"
}`
### Response:
* Status Code:201
* body:
`
{ 
  "id":1,
  "username": "John Doe",
  "email": "john.doe@example.com",
}`

## GET /api/users/:userId
Fetches details of a specific user by their `userId`.
### Parameters:
* `userId`(integer): the Id of the user
### Response:
*Status Code: `200 OK`
* Body:
`{
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@example.com"
}
`

## PUT /api/users/:userId 
Update details of a specific user by their `userId`.

### Request Body:
you can update on
* `username` (string): The name of the user.
* `email` (string): The email of the user.
* `password` (string): The password of the user.
### Example Request:
it can be any of the attributes
`
{
  "username": "John Doe",
  "email": "john.doe@example.com",
  "password": "password123"
}
### Response:
* Status Code: `203 OK`
* Body:
`{
  "id": 1,
   "username": "John Doe",
  "email": "john.doe@example.com",
}
`

## Delete /api/users/:userId 
Delete a user by their `userId`.
### Parameters:
* `userId`(integer): the Id of the user
### Response:
* Status Code: `202 OK`
* Body:
`{
  "id": 1,
   "username": "John Doe",
  "email": "john.doe@example.com",
}
`