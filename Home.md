![Frame 1](https://user-images.githubusercontent.com/67996941/189488811-0a1bf514-5e20-4d6f-95f9-ad3e5462abb1.png)

The [BTE NYC](https://discord.gg/nMJMMBR) Progress API is an [ExpressJS](https://expressjs.com/) and [typeorm](https://typeorm.io/) based REST-API providing various endpoints regarding the Build The Earth New York City Project´s Progress, but also endpoints for accessing data from the global Build The Earth Minefact Network.

#  Authentication

The API uses an API-Key and Permission based Authentication System. API Keys are given out to all Staff Members of the BTE NYC Discord. Other People may also get access. The API Key has to be added to every request made in either the Body or as an Query Parameter.

Example:
```js
fetch(`https://progressbackend.minefact.de`, {
  method: "get",
  body: {
    apiKey: "...",
    ...
  },
})
  .then((response) => response.json())
  .then((json) => ...);
```