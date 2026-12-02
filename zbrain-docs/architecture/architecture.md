> **Imported codebase.**

# Architecture: Watch Store and Todo List

The workspace holds two independent single-page applications (SPAs): the Watch Store in `ecommerce/` and the Todo List in `todolist/`. Both run entirely in the browser with no backend server. The Watch Store fetches product data from FakeStoreAPI and stores the cart in the browser's local storage. The Todo List stores all task data in the browser's local storage. The enhancements add edit mode, filter tabs, persistence and keyboard accessibility to the existing Redux slice.

## Stack and templates

| Part | Choice | Why | Rejected | Cost |
| --- | --- | --- | --- | --- |
| Watch Store app | Vite + React 18 + JSX (existing code) | All FR-01 to FR-09 are browser-only; no server rendering is needed. The existing code uses this stack. | nextjs-ts: server rendering adds no value for a client-side cart. | JSX gives no compile-time type checks. |
| Todo List app | Vite + React 18 + JSX (existing code) | All FR-10 to FR-28 are browser-only. The existing code uses this stack. | nextjs-ts: no server-rendered pages needed. | JSX gives no compile-time type checks. |
| State management | Redux Toolkit 2.2.x (existing code) | Both apps already use Redux Toolkit for cart and todo state. FR-07 and FR-23 require localStorage integration with the Redux store. | React Context: the existing code uses Redux Toolkit throughout. | Adds a dependency; overkill for a single-page app, but already present. |
| Styling | Tailwind Cascading Style Sheets (CSS) 3 (existing code) | Both apps already use Tailwind CSS 3. | CSS modules: existing code uses Tailwind. | None beyond the existing setup. |
| Product data | FakeStoreAPI (existing code) | FR-01 requires a product catalogue. The existing code fetches from `https://fakestoreapi.com/products`. | A local mock: the existing code uses the live API. | Depends on an external service being reachable. |

## Workspace layout

```text
ecommerce/            Watch Store SPA
  src/
    components/       Navbar, ProductList, Cart
    reducers/         cartReducer (Redux slice)
    store.js          Redux store for the Watch Store
    App.jsx           Router and Provider root
todolist/             Todo List SPA
  src/
    components/       TodoList (enhanced with edit, filter, accessibility)
    reducers/         addReducer (Redux slice, extended)
    store.js          Redux store with localStorage subscriber
    App.jsx           Provider root
zbrain-docs/          Planning documents
```

## Environment variables

### Watch Store app

| Name | Purpose | Secret | Example |
| --- | --- | --- | --- |
| `VITE_FAKESTORE_URL` | Base URL for the FakeStoreAPI product endpoint | No | `https://fakestoreapi.com` |

### Todo List app

None, because the Todo List app reads from and writes to localStorage only, with no external service calls.

## Components

| Component | Type and technology | Runs on | Owns data | FR ids |
| --- | --- | --- | --- | --- |
| Watch Store app | Single-page app: React 18, Vite, Redux Toolkit, Tailwind CSS | Browser | None (data from FakeStoreAPI and localStorage) | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06, FR-07, FR-08, FR-09 |
| Todo List app | Single-page app: React 18, Vite, Redux Toolkit, Tailwind CSS | Browser | None (data in localStorage) | FR-10, FR-11, FR-12, FR-13, FR-14, FR-15, FR-16, FR-17, FR-18, FR-19, FR-20, FR-21, FR-22, FR-23, FR-24, FR-25, FR-26, FR-27, FR-28 |
| FakeStoreAPI | External Representational State Transfer (REST) API: third-party | External | Product catalogue | FR-01, FR-02 |

## Data flow

### Shopper: browse products and add to cart

1. The browser loads the Watch Store app and mounts the Redux store.
2. `ProductList` calls `fetch` against FakeStoreAPI on mount; `loading` state is `true`.
3. FakeStoreAPI returns a JSON array of products; `loading` becomes `false` and the product cards render.
4. The shopper clicks Add to Cart; `ProductList` dispatches `addCart` to the Redux store.
5. `cartReducer` appends the product to `state.cart.cart` and writes the updated array to localStorage key `"cart"`.
6. `Navbar` reads `state.cart.cart.length` from the store and renders the badge count.

### Shopper: review and update the cart

1. The shopper navigates to `/cart`; `Cart` reads `state.cart.cart` from the Redux store.
2. If the cart array is empty, `Cart` renders the empty-cart message.
3. The shopper clicks Remove; `Cart` dispatches `removeCart` with the product id.
4. `cartReducer` filters out the product and writes the updated array to localStorage key `"cart"`.

### User: add and complete tasks

1. The browser loads the Todo List app; the Redux store initialises with todos read from localStorage key `"todos"`.
2. `TodoList` reads `state.todos.todos` and `state.todos.filter` from the store.
3. The user types text and submits; `TodoList` dispatches `addTodo` after trimming whitespace.
4. The store subscriber writes `state.todos.todos` to localStorage key `"todos"`.
5. The user clicks a task text; `TodoList` dispatches `toggleTodo`.
6. The store subscriber writes the updated todos to localStorage.

### User: edit a task

1. The user double-clicks a task text or activates the Edit control; `TodoList` sets local state `editingId` to the task id and `editText` to its current text.
2. The user changes the text in the inline input.
3. The user confirms with Enter or blur; `TodoList` dispatches `editTodo` with the new non-empty text, then clears `editingId`.
4. If the text is empty on confirm, `TodoList` clears `editingId` without dispatching, reverting to the original text.
5. If the user presses Escape, `TodoList` clears `editingId` without dispatching.
6. The store subscriber writes the updated todos to localStorage.

### User: filter tasks by status

1. `TodoList` renders three tab buttons; the active tab reads from `state.todos.filter` in the Redux store.
2. The user clicks a tab; `TodoList` dispatches `setFilter` with the tab value.
3. `TodoList` derives the visible list by filtering `state.todos.todos` against `state.todos.filter`.
4. If the derived list is empty, `TodoList` renders the tab-specific empty-state message.

## Integrations

| System | What the app does with it | Direction | Auth | FR ids |
| --- | --- | --- | --- | --- |
| FakeStoreAPI | Fetches the full product list on page load | Outbound | None | FR-01, FR-02 |

## API contract

None, because neither app exposes or consumes a first-party API. The Watch Store calls the third-party FakeStoreAPI directly from the browser.

## AI components

None, because neither app uses an AI model, agent or retrieval-augmented generation (RAG) pipeline.

## Redux store design

The Watch Store Redux store has one slice, `cart`, with state shape `{ cart: [] }`. The slice loads from localStorage on `initialState` and writes to localStorage inside each reducer action (`addCart`, `removeCart`). This in-reducer write is the existing code's pattern and is preserved unchanged (FR-07, source: existing code).

The Todo List Redux store has one slice, `todos`, with state shape `{ todos: [], filter: 'all' }`. The `filter` field is stored in Redux so that its value survives component remounts within the same session. The store adds two new actions to the existing `addTodo`, `removeTodo` and `toggleTodo`:

- `editTodo`: takes `{ id, text }` and updates the matching todo's text in the array.
- `setFilter`: takes a string value of `'all'`, `'active'` or `'completed'` and sets `state.todos.filter`.

A Redux store subscriber attached in `store.js` calls `localStorage.setItem('todos', JSON.stringify(state.todos.todos))` on every state change. The initial state is loaded with `const saved = localStorage.getItem('todos'); return saved ? JSON.parse(saved) : []` as the initial value for `todos`. The `filter` field is not persisted; it resets to `'all'` on page reload (FR-19 states the default tab is All).

## Edit mode design

Edit mode is tracked in local React state inside `TodoList`, not in Redux. It is transient user interface (UI) state that need not survive a page reload. `TodoList` holds two values: `editingId` and `editText`. `editingId` is the id of the task in edit mode, or `null`. `editText` is the current text in the edit input.

When `editingId` matches a task's id, that task renders an inline text input pre-filled with `editText`. Confirm and blur dispatch `editTodo` and clear `editingId`. Escape and empty-confirm clear `editingId` without dispatching (FR-15 to FR-18, source: S2).

## Accessibility implementation

Each task row in `TodoList` renders an Edit button and a Delete button. Both receive `tabIndex={0}` so the Tab key reaches them (FR-24). Their `aria-label` attributes are set to "Edit" followed by the task text, and "Delete" followed by the task text, respectively (FR-25). The task text span receives an `onClick` handler for toggle and an `onDoubleClick` handler for entering edit mode (FR-13, FR-15). The edit input receives `onKeyDown` handlers for Enter and Escape (FR-16, FR-18).

## Empty state implementation

`TodoList` derives the visible list from `state.todos.todos` filtered by `state.todos.filter`. Empty-state messages are rendered when the derived list length is 0. All tab empty state shows "No tasks yet -- add one above!" (FR-26). Active tab empty state shows "No active tasks." (FR-27). Completed tab empty state shows "No completed tasks." (FR-28).

## Implementation steps

1. Add `editTodo` and `setFilter` actions to `todolist/src/reducers/addReducer.js`. Update the initial state to `{ todos: loadFromLocalStorage(), filter: 'all' }`.
2. Attach a store subscriber in `todolist/src/store.js` that writes `state.todos.todos` to localStorage key `"todos"` on every state change.
3. Update `todolist/src/components/todoList.jsx`: add local state `editingId` and `editText`, and render the filter tab buttons.
4. Add filter-derived list logic, inline edit input, accessible labels, tabIndex on controls, and empty-state messages to `todoList.jsx`.
5. Set `VITE_FAKESTORE_URL` in `ecommerce/.env.example` and update `ecommerce/src/components/products.jsx` to read the base URL from `import.meta.env.VITE_FAKESTORE_URL` with a fallback of `https://fakestoreapi.com`.

## Technical requirements

| TR id | Kind | Requirement | FR ids covered |
| --- | --- | --- | --- |
| TR-01 | Feature | The Watch Store app must fetch the product catalogue from FakeStoreAPI on page load. Each product card must show title, image, truncated description, price and rating. | FR-01 |
| TR-02 | Feature | The Watch Store app must set a boolean `loading` state to `true` before the fetch and to `false` after, and must render a loading indicator while `loading` is `true`. | FR-02 |
| TR-03 | Feature | The Watch Store `cartReducer` must expose an `addCart` action that appends the product object to `state.cart.cart` and writes the updated array to localStorage key `"cart"`. | FR-03, FR-07 |
| TR-04 | Feature | The `Cart` component must read `state.cart.cart` from the Redux store and render one row per item with its title, image and price. | FR-04 |
| TR-05 | Feature | The Watch Store `cartReducer` must expose a `removeCart` action that removes the product with the matching id from `state.cart.cart` and writes the updated array to localStorage key `"cart"`. | FR-05, FR-07 |
| TR-06 | Feature | The `Cart` component must render the text "Your cart is currently empty." when `state.cart.cart.length` is 0. | FR-06 |
| TR-07 | Feature | The Watch Store `cartReducer` must initialise `state.cart.cart` by parsing the value at localStorage key `"cart"`, defaulting to an empty array when the key is absent. | FR-07 |
| TR-08 | Feature | The `Navbar` component must render on every route in the Watch Store and must include a link to `"/"` and a link to `"/cart"` with a cart icon. | FR-08 |
| TR-09 | Feature | The `Navbar` component must render a badge showing `state.cart.cart.length` on the cart icon when `state.cart.cart.length` is greater than or equal to 1. | FR-09 |
| TR-10 | Feature | The Todo List `addTodo` action must add a new todo with the given text and `completed: false` only when the trimmed text is non-empty. | FR-10, FR-11 |
| TR-11 | Feature | The `TodoList` component must dispatch `addTodo` when the user presses Enter in the task input field. | FR-12 |
| TR-12 | Feature | The `TodoList` component must dispatch `toggleTodo` when the user clicks the task text, and must apply a strikethrough style when the todo's `completed` field is `true`. | FR-13 |
| TR-13 | Feature | The Todo List `removeTodo` action must remove the todo with the matching id. The `TodoList` component must dispatch `removeTodo` when the user activates the Delete control. | FR-14 |
| TR-14 | Feature | When the user double-clicks a task text or activates the Edit control, `TodoList` must set `editingId` to the todo's id and `editText` to its current text. It must render an inline input in place of the task text. | FR-15 |
| TR-15 | Feature | The `TodoList` component must dispatch `editTodo` with the trimmed non-empty text and clear `editingId` when the user presses Enter or blurs the edit input. | FR-16 |
| TR-16 | Feature | The `TodoList` component must clear `editingId` without dispatching when the user confirms with empty or whitespace-only text in the edit input. | FR-17 |
| TR-17 | Feature | The `TodoList` component must clear `editingId` without dispatching when the user presses Escape in the edit input. | FR-18 |
| TR-18 | Feature | The Todo List `addReducer` must expose a `setFilter` action that sets `state.todos.filter` to `'all'`, `'active'` or `'completed'`. The `TodoList` component must render three tab buttons and dispatch `setFilter` on click. The default value of `state.todos.filter` is `'all'`. | FR-19 |
| TR-19 | Feature | The `TodoList` component must derive the visible list as all todos when `state.todos.filter` is `'all'`. | FR-20 |
| TR-20 | Feature | The `TodoList` component must derive the visible list as todos where `completed` is `false` when `state.todos.filter` is `'active'`. | FR-21 |
| TR-21 | Feature | The `TodoList` component must derive the visible list as todos where `completed` is `true` when `state.todos.filter` is `'completed'`. | FR-22 |
| TR-22 | Feature | The Todo List Redux store must attach a subscriber that calls `localStorage.setItem('todos', JSON.stringify(state.todos.todos))` on every state change. The initial `todos` value must be loaded from localStorage key `"todos"`, defaulting to an empty array. | FR-23 |
| TR-23 | Feature | The Edit and Delete buttons in each task row must have `tabIndex={0}` so the Tab key reaches them. | FR-24 |
| TR-24 | Feature | The Edit button for each task must have `aria-label` set to `"Edit "` followed by the task text. The Delete button must have `aria-label` set to `"Delete "` followed by the task text. | FR-25 |
| TR-25 | Feature | The `TodoList` component must render "No tasks yet -- add one above!" in place of the task list when the derived visible list is empty and `state.todos.filter` is `'all'`. | FR-26 |
| TR-26 | Feature | The `TodoList` component must render "No active tasks." in place of the task list when the derived visible list is empty and `state.todos.filter` is `'active'`. | FR-27 |
| TR-27 | Feature | The `TodoList` component must render "No completed tasks." in place of the task list when the derived visible list is empty and `state.todos.filter` is `'completed'`. | FR-28 |
| TR-28 | Quality | Each app must load and become interactive in the browser within 3 seconds on a standard broadband connection, excluding FakeStoreAPI response time (AI Developer, 2026-12-02). | Whole app |
| TR-29 | Constraint | Neither app must include a backend server; all state must be managed in the browser using the Redux store and localStorage. | Whole app |
| TR-30 | Constraint | Both apps must run as static files served by Vite's dev server in development and by a static file server in production. | Whole app |

## Non-goals

- Authentication or user accounts: neither app has a sign-in flow; all data is per-browser (source: existing code has no auth).
- A shared backend or API between the two apps: they are independent SPAs with no server (source: existing code, S1).
- Server-side persistence: data lives in localStorage only (source: S1, S2).
- TypeScript migration of existing JSX files: the request does not ask for it, and no new files add TypeScript (source: S1).

## Open questions

| Id | Question | Changes | Who answers | Answer | Date |
| --- | --- | --- | --- | --- | --- |
| Q1 | Should duplicate products be allowed in the cart, or is each product limited to one entry? | TR-03, FR-03 | Product owner | Open | 2026-12-02 |
