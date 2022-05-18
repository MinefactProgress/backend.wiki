# List of all API Routes

## User Auth

### Login
> /login
* Type: POST
* Permission: Default

### Create User
> /api/users/create
* Type: POST
* Permission: Moderator

### Get User Data
> /api/users/get/:user
* Type: GET
* Permission: Admin
* Params: 
`user: User ID (Optional)`

### Delete User
> /api/users/delete
* Type: POST
* Permission: Admin

## General

### Network Ping
> /api/network/ping/:server
* Type: GET
* Permission: Default
* Params: 
`server: Server Name (Optional)`

### Progress
> /api/progress
* Type: GET
* Permission: Default

## Admin

### Progress
> /api/admin/status
* Type: GET
* Permission: Admin