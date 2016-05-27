The front end for intern-assassins is defined as everything under `src/site`, along with shared definitions in `src/shared`.

### Technology

* **Less** - Compiles to CSS for styles.
* **React** - Generates view components with application state.
* **RequireJS** - Asynchronously file loader.
* **Socket.io** - Receives real-time messages from the server.
* **TypeScript** - The one *true* dev language.

### General Structure

Everything starts with `src/site/index.html`. Scripts (React components) are stored in `src/site/scripts` and styles (`.less` files) are stored in `src/site/styles`.

All source files are `.ts` or `.tsx`, and are compiled in-place to `.js`. These are in turn bundled into `src/site/scripts/bundled/main.js`.

`index.html` loads RequireJS with a `data-main="scripts/index"`, which causes `src/site/scripts/index.js` to be loaded immediately. That `index.js` in turn loads the bundled `main.js`, which requires the `"main"` script, defined in `src/site/scripts/main.tsx`.

#### `<App />`

The entire application state is stored within the root `<App />` component, defined in `src/site/scripts/components/apps/App.tsx`. This is loaded by `"main"` and renders either an `AppAnonymous` or `AppLoggedIn`, depending on whether the user has had their login information stored in `localStorage`.

#### `<AppAnonymous />`

This contains a login form for user information. When submitted using the SDK (`src/site/scripts/sdk/sdk.ts`), if a 200 OK  is received from the server that information is saved to localStorage and the root `App` will switch to showing an `AppLoggedIn` component.

#### `<AppLoggedIn />`

This contains the activity bar (`src/site/scripts/components/activitybar/activitybar.tsx`) and user profile (`src/site/scripts/components/profile/profile.tsx`).

The activity bar renders any messages received from socket.io, which are state in the root `<App />` and passed down as props.

The profile renders the user's information and action buttons. 

#### `<AppAdmin />`

Administrator users will see an admin page instead.
This has a table of all user information (more to be added).

### Security

Note that there is ***no security*** in this application.
A lack of encryption is intentional, as the game should not store any sensitive data.

This was also made for Microsoft interns, including security specialists.
If they wanted to hack the server they would, regardless of security precautions.

Keep things friendly.