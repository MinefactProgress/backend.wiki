## Network Ping
Ping the Build The Earth Minecraft Network

### Authentication
None

### URL
`GET /network/ping`

### Request Data
| Parameter  | Type | Description | |
| ------------- | ------------- | ------------- | ------------- |
| type  | [java/bedrock/spigot]  | The type of server(s) to ping | Query, Optional |

### _Example Request_
```js
fetch(`https://progressbackend.minefact.de/api/network/ping?type=java`, {
  method: "get",
  body: {
    apiKey: "..."
  },
})
  .then((response) => response.json())
  .then((json) => ...);
```
### Response Data
```json
{
  "online": boolean,
  "ip": {
    "default": string,
    "fallback": string
  },
  "version": {
    "fullName": string,
    "name": string,
    "protocol": integer,
    "support": string
  },
  "players": {
    "total": integer,
    "max": integer,
    "groups": {
      "hub": integer,
      "plot": integer,
      "buildteams": integer,
      "other": integer
    }
  },
  "motd": {
    "raw": string,
    "clean": string,
    "html": string,
    "serverNews": string,
    "rows": [string, string]
  },
  "favicon": string,
  "srvRecord": {
    "host": string,
    "port": integer
  }
}

```

### _Example Response_
```json
{
  "java": {
    "online": true,
    "ip": {
      "default": "buildtheearth.net:25565",
      "fallback": "network.buildtheearth.net:25565"
    },
    "version": {
      "fullName": "Waterfall 1.12.2",
      "name": "1.12.2",
      "protocol": 47,
      "support": "1.8-1.19"
    },
    "players": {
      "total": 25,
      "max": 500,
      "groups": {
        "hub": 3,
        "plot": 10,
        "buildteams": 10,
        "other": 2
      }
    },
    "motd": {
      "raw": "§bBuildTheEarth§7.§bnet §6Network  §7|  [§d1.8§7-§d1.19§7]§f\n§8§k|||§f  NEW §a» §b+ §e§l1.19 §fSupport  §8§k|||",
      "clean": "BuildTheEarth.net Network  |  [1.8-1.19]\n|||  NEW » + 1.19 Support  |||",
      "html": "<span><span style=\"color: #55FFFF;\">BuildTheEarth</span><span style=\"color: #AAAAAA;\">.</span><span style=\"color: #55FFFF;\">net </span><span style=\"color: #FFAA00;\">Network  </span><span style=\"color: #AAAAAA;\">|  [</span><span style=\"color: #FF55FF;\">1.8</span><span style=\"color: #AAAAAA;\">-</span><span style=\"color: #FF55FF;\">1.19</span><span style=\"color: #AAAAAA;\">]</span><span style=\"color: #FFFFFF;\">\n</span><span class=\"minecraft-formatting-obfuscated\" style=\"color: #555555;\">|||</span><span style=\"color: #FFFFFF;\">  NEW </span><span style=\"color: #55FF55;\">» </span><span style=\"color: #55FFFF;\">+ </span><span style=\"color: #FFFF55; font-weight: bold;\">1.19 </span><span style=\"color: #FFFFFF;\">Support  </span><span class=\"minecraft-formatting-obfuscated\" style=\"color: #555555;\">|||</span></span>",
      "serverNews": "NEW » + 1.19 Support",
      "rows": [
        "BuildTheEarth.net Network  |  [1.8-1.19]",
        "|||  NEW » + 1.19 Support  |||"
      ]
    },
    "favicon": "data:image/png;base64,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",
    "srvRecord": {
      "host": "network.buildtheearth.net",
      "port": 25565
    }
  }
}
```

## Server Ping
Ping a Server of the Build The Earth Network

### Authentication
None

### URL
`GET /network/ping/:server`

### Request Data
| Parameter  | Type | Description | |
| ------------- | ------------- | ------------- | ------------- |
| server | string  | The server to ping | Params |

### _Example Request_
```js
fetch(`https://progressbackend.minefact.de/api/network/ping/Hub1`, {
  method: "get",
  body: {
    apiKey: "..."
  },
})
  .then((response) => response.json())
  .then((json) => ...);
```
### Response Data
```json
{
  "online": boolean,
  "ip": {
    "default": string,
    "fallback": string
  },
  "version": {
    "fullName": string,
    "name": string,
    "protocol": integer,
    "support": string
  },
  "players": {
    "total": integer,
    "max": integer,
    "groups": {
      "hub": integer,
      "plot": integer,
      "buildteams": integer,
      "other": integer
    }
  },
  "motd": {
    "raw": string,
    "clean": string,
    "html": string,
    "serverNews": string,
    "rows": [string, string]
  },
  "favicon": string,
  "srvRecord": {
    "host": string,
    "port": integer
  }
}

```

### _Example Response_
```json
{
  "online": true,
  "ip": "144.217.77.29:25590",
  "version": {
    "name": "Paper 1.17.1",
    "protocol": 756
  },
  "players": {
    "online": 1,
    "max": 500,
    "sample": []
  },
  "motd": {
    "raw": "§fMineFact Servernetzwerk",
    "clean": "MineFact Servernetzwerk",
    "html": "<span><span style=\"color: #FFFFFF;\">MineFact Servernetzwerk</span></span>"
  },
  "favicon": "data:image/png;base64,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",
  "srvRecord": null
}
```

## Progress Overview
Get the Progress overview of the Project

**!! This Endpoint returns nearly 2MB of Data !!**

### Authentication
None

### URL
`GET /progress`

### Request Data
| Parameter  | Type | Description | |
| ------------- | ------------- | ------------- | ------------- |

### _Example Request_
```js
fetch(`https://progressbackend.minefact.de/api/progress`, {
  method: "get",
  body: {
    apiKey: "..."
  },
})
  .then((response) => response.json())
  .then((json) => ...);
```
### Response Data
To large

### _Example Response_
To large