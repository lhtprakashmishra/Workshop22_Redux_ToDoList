# Architecture diagram: Watch Store and Todo List

```mermaid
flowchart LR
  shopper["Shopper<br/>Person"]
  user["User<br/>Person"]
  subgraph aws ["Customer AWS account"]
    wsapp["Watch Store app<br/>Single-page app: React 18, Vite, Redux Toolkit"]
    todoapp["Todo List app<br/>Single-page app: React 18, Vite, Redux Toolkit"]
  end
  fakestore["FakeStoreAPI<br/>External REST API: third-party"]

  shopper -->|"Browses products and manages cart: HTTPS"| wsapp
  user -->|"Adds, edits, filters and deletes tasks: HTTPS"| todoapp
  wsapp -->|"Fetches product catalogue: JSON over HTTPS"| fakestore
```

Container view of the Watch Store and Todo List applications. Boxes are people or running applications; FakeStoreAPI is an external service outside the customer's AWS account. Each app's Redux store and localStorage are inside its container boundary and are not drawn separately. Neither app has a backend server.
