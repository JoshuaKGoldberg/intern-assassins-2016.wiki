The back end for intern-assassins is defined as everything under src/server, along with shared definitions in src/shared.

### Technology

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

The server API is routed under the `/api/*` path by methods in the Api class, defined in `src/server/api.ts`.

Traditional storage (`/api/kills`, `/api/players`) is managed by subclasses of the `StorageTable` class defined in `src/server/storage/storagetable.ts`.
The class is templated across the data type stored and provides overrideable handlers for `GET`, `DELETE`, `POST`, and `PUT` requests.
This will typically be a templated `IReport` as defined in `src/shared/actions.ts`, which stores details on a record's creation.

#### `/api/login`

POST messages to `/api/login` are responded to with either a `200` (`OK`) or `401` (`UNAUTHORIZED`).
Request bodies should contain all members of the `ICredentials` interface defined in `src/shared/login.ts`.

#### `/api/kills`

Kills are managed with the `KillClaimsTable` class in `src/server/storage/killclaimstable.ts`.

#### `/api/user`, `/api/users`

Players are managed with the `UserTable` class in `src/server/storage/usertable.ts` and the `UsersTable` class in `src/server/storage/userstable.ts`.
`UserTable` (singular) performs operations for a single user; `UsersTable` (plural) performs operations for multiple.

### Database?

Nope - just a few in-memory objects.
https://github.com/JoshuaKGoldberg/intern-assassins/issues/6

### Socket.IO

The `Server` class contains `sockets` member that emits events received from its `api` member.
The `Api` class fires report callbacks for activity in its members.