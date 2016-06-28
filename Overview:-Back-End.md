The back end for intern-assassins is defined as everything under src/server, along with shared definitions in src/shared.

### Technology

* **Cucumber** - Runs [.feature](https://github.com/cucumber/cucumber/wiki/Gherkin)-based integration tests.
* **NPM** - Package manager for Node.js.
    * `body-parser` - `express` middleware for parsing request bodies as JSON.
    * `express` - NPM module for creating a simple web server.
    * `http` - Node package for wrapping HTTP requests and responses.
    * `url` - Node package for manipulating URLs.
* **Node.js** - Server-side JavaScript.
* **Socket.io** - Sends real-time messages to clients.
* **TypeScript** - The one *true* dev language.

### General Structure

Everything starts with `src/main.ts`.
Settings are read from `assassins.json` into a new Server (`src/server/server.ts`), which starts an `express` server running via `http`.

#### Static resources

All files under `src/site` are served as static content mapped to `/` via `express`.
The `node_modules` directory  is also mapped to `/`.
See `src/server/server.ts`'s constructor.

### API

*These were refactored recently. Ping @jogol for help. The following information is outdated.*

The server API is routed under the `/api/*` path by methods in the Api class, defined in `src/server/api.ts`.

Traditional storage (`/api/kills`, `/api/users`, etc.) is managed by subclasses of the `Endpoint` class defined in `src/server/storage/endpoint.ts`.
The class is templated across the data type stored and provides overrideable handlers for `DELETE, `GET`, `POST`, and `PUT` requests.


#### `/api/login`

POST messages to `/api/login` are responded to with either a `200` (`OK`) or `401` (`UNAUTHORIZED`).
Request bodies should contain all members of the `ICredentials` interface defined in `src/shared/login.ts`.

#### `/api/kills`

Kills are managed with the `KillClaimsEndpoint` class in `src/server/storage/killclaimsendpoint.ts`.

#### `/api/user`, `/api/users`

Users are managed with the `UserEndpoint` class in `src/server/storage/userendpoint.ts` and the `UsersEndpoint` class in `src/server/storage/usersendpoint.ts`.
`UserEndpoint` (singular) performs operations for the requesting user (retrieving their info); `UsersEndpoint` (plural) performs operations for users in general.

### Database

MongoDB. See `src/server/database.ts`.

### Socket.IO

The `Server` class contains `sockets` member that emits events received from its `api` member.
The `Api` class fires report callbacks for activity in its members.