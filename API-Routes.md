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

### Status
> /api/admin/status
* Type: GET
* Permission: Admin

### SQL Query
> /api/admin/query
* Type: GET
* Permission: Admin
* Params:
`query: SQL query`

### Get Admin Settings
> /api/admin/settings/get/:setting
* Type: GET
* Permission: Default (each setting has its own permission)
* Params:
`setting: Setting name (Optional)`

### Set Admin Settings
> /api/admin/settings/set
* Type: POST
* Permission: Admin

### Get Random Image
> /api/admin/getrandomimage
* Type: GET
* Permission: Admin