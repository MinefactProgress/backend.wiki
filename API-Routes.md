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
`setting: Setting Name (Optional)`

### Set Admin Settings
> /api/admin/settings/set
* Type: POST
* Permission: Admin

### Get Random Image
> /api/admin/getrandomimage
* Type: GET
* Permission: Admin

## Districts

### Get District
> /api/districts/get/:name
* Type: GET
* Permission: Default
* Params:
`name: District Name (Optional)`

### Create District
> /api/districts/create
* Type: POST
* Permission: Admin

### Delete District
> /api/districts/delete
* Type: POST
* Permission: Admin

### Edit District
> /api/districts/edit
* Type: POST
* Permission: Admin

## Blocks

### Get Blocks
> /api/blocks/get/:district/:blockID
* Type: GET
* Permission: Default
* Params:
`district: District Name (Optional), blockID: ID of the Block (Optional)`

### Create Block
> /api/blocks/create
* Type: POST
* Permission: Admin

### Create multiple Blocks
> /api/blocks/createmultiple
* Type: POST
* Permission: Admin

### Delete Block
> /api/blocks/delete
* Type: POST
* Permission: Admin

### Add Location
> /api/blocks/addLocation
* Type: POST
* Permission: Builder

### Remove Location
> /api/blocks/removeLocation
* Type: POST
* Permission: Builder

### Set Progress
> /api/blocks/setProgress
* Type: POST
* Permission: Builder

### Set Details
> /api/blocks/setDetails
* Type: POST
* Permission: Builder

### Set Builder
> /api/blocks/setBuilder
* Type: POST
* Permission: Builder

### Add Builder
> /api/blocks/addBuilder
* Type: POST
* Permission: Builder

### Remove Builder
> /api/blocks/removeBuilder
* Type: POST
* Permission: Builder

## Claims

### Get Claims
> /api/claims/:name
* Type: GET
* Permission: Default
* Params:
`name: Name of the Builder`

## Player Stats

### Get Player Stats
> /api/playerstats/get/:date
* Type: GET
* Permission: Default
* Params:
`date: Date, Format: yyyy-MM-dd or dd.MM.yyyy (Optional)`

## Projects

### Get Projects
> /api/projects/get/:date
* Type: GET
* Permission: Default
* Params:
`date: Date, Format: yyyy-MM-dd or dd.MM.yyyy (Optional)`

### Set Projects
> /api/projects/set
* Type: POST
* Permission: Admin

### Get Project Milestones
> /api/projects/milestones/:scale
* Type: GET
* Permission: Default
* Params:
`scale: Scale of Milestones`

## Minecraft

### Get Player
> /api/minecraft/users/get/:user
* Type: GET
* Permission: Default
* Params:
`user: Username or UUID of Player (Optional)`

### Create Player
> /api/minecraft/users/register
* Type: POST
* Permission: Admin

### Delete Player
> /api/minecraft/users/delete
* Type: POST
* Permission: Admin

### Update Player
> /api/minecraft/users/set
* Type: POST
* Permission: Admin

### Update Player Settings
> /api/minecraft/users/setSettings
* Type: POST
* Permission: Admin

## Webhooks

### Get Webhook
> /api/webhooks/get/:name
* Type: GET
* Permission: Admin
* Params:
`name: Name of Webhook (Optional)`

### Create Webhook
> /api/webhooks/create
* Type: POST
* Permission: Admin

### Delete Webhook
> /api/webhooks/delete
* Type: POST
* Permission: Admin

### Update Webhook
> /api/webhooks/update
* Type: POST
* Permission: Admin

### Send Webhook
> /api/webhooks/send
* Type: POST
* Permission: Default (each webhook has its own permission)

## Sheet Imports

### Projects
> /api/import/projects
* Type: GET
* Permission: Admin

### Player Stats
> /api/import/playerstats
* Type: GET
* Permission: Admin

### Districts
> /api/import/districts
* Type: GET
* Permission: Admin

### Projects
> /api/import/blocks/:district
* Type: GET
* Permission: Admin
* Params:
`district: District to import blocks from`