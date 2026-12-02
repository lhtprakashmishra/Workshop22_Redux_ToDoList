# User journeys: Watch Store and Todo List

These journeys cover how a shopper uses the Watch Store and how a user manages tasks in the Todo List.

## Journeys
| User type | Journey | FR ids |
| --- | --- | --- |
| Shopper | Browse products and add to cart | FR-01, FR-02, FR-03, FR-08, FR-09 |
| Shopper | Review and update the cart | FR-04, FR-05, FR-06, FR-07, FR-08 |
| User | Add and complete tasks | FR-10, FR-11, FR-12, FR-13 |
| User | Edit a task | FR-15, FR-16, FR-17, FR-18 |
| User | Filter tasks by status | FR-19, FR-20, FR-21, FR-22, FR-26, FR-27, FR-28 |
| User | Delete a task | FR-14, FR-24, FR-25 |

## Shopper: browse products and add to cart
When: a shopper wants to find products to buy.
Done when: the chosen products are in the cart.

1. Shopper opens the product listing page. (FR-08)
2. The app shows a loading indicator while the product catalogue loads. (FR-02)
3. The app displays product cards with title, image, truncated description, price and rating. (FR-01)
4. The app shows a badge on the cart icon with the current item count. (FR-09)
5. Shopper clicks Add to Cart on a product. (FR-03)
6. The app adds the product to the cart and updates the cart count on the navbar. (FR-03, FR-07, FR-09)

If things go differently:
- 3a. The product catalogue fails to load: the loading indicator disappears and no product cards appear; back to step 2 after the user refreshes.

```mermaid
flowchart TD
  s1["Step 1: Shopper opens the product listing page"] --> s2["Step 2: The app shows a loading indicator while the product catalogue loads"]
  s2 --> s3["Step 3: The app displays product cards with title, image, truncated description, price and rating"]
  s3 --> s4["Step 4: The app shows a badge on the cart icon with the current item count"]
  s4 --> s5["Step 5: Shopper clicks Add to Cart on a product"]
  s5 --> s6["Step 6: The app adds the product to the cart and updates the cart count on the navbar"]
  s3 -.-> x3a["Step 3a: The product catalogue fails to load"]
  x3a -.-> s2
```

## Shopper: review and update the cart
When: a shopper wants to see or change the contents of their cart.
Done when: the cart reflects the shopper's intended selection.

1. Shopper navigates to the cart page using the navbar. (FR-08)
2. The app lists every product in the cart with its title, image and price. (FR-04, FR-07)
3. Shopper clicks Remove on a product. (FR-05)
4. The app removes that product from the list and updates the cart count on the navbar. (FR-05, FR-07, FR-09)

If things go differently:
- 2a. The cart is empty: the app shows "Your cart is currently empty." instead of a product list; journey ends. (FR-06)

```mermaid
flowchart TD
  s1["Step 1: Shopper navigates to the cart page using the navbar"] --> s2["Step 2: The app lists every product in the cart with its title, image and price"]
  s2 --> s3["Step 3: Shopper clicks Remove on a product"]
  s3 --> s4["Step 4: The app removes that product from the list and updates the cart count on the navbar"]
  s2 -.-> x2a["Step 2a: The cart is empty"]
```

## User: add and complete tasks
When: a user wants to record a new task or mark one done.
Done when: the task is in the list with the correct completed state.

1. User types task text into the input field. (FR-10, FR-12)
2. User submits the task by clicking the Add control or pressing Enter. (FR-10, FR-12)
3. The app adds the task to the list with a completed state of false. (FR-10)
4. User clicks the task text to toggle its completed state. (FR-13)
5. The app shows the task with a strikethrough when completed, and without one when active. (FR-13)

If things go differently:
- 2a. The user submits empty or whitespace-only text: the app does not add a task; back to step 1. (FR-11)

```mermaid
flowchart TD
  s1["Step 1: User types task text into the input field"] --> s2["Step 2: User submits the task by clicking the Add control or pressing Enter"]
  s2 --> s3["Step 3: The app adds the task to the list with a completed state of false"]
  s3 --> s4["Step 4: User clicks the task text to toggle its completed state"]
  s4 --> s5["Step 5: The app shows the task with a strikethrough when completed, and without one when active"]
  s2 -.-> x2a["Step 2a: The user submits empty or whitespace-only text"]
  x2a -.-> s1
```

## User: edit a task
When: a user wants to change the text of an existing task.
Done when: the task shows the new text in view mode.

1. User double-clicks the task text or activates the Edit control. (FR-15)
2. The app enters edit mode, replacing the task text with an editable input pre-filled with the current text. (FR-15)
3. User changes the text. (FR-16)
4. User confirms by pressing Enter or moving focus away from the input. (FR-16)
5. The app saves the new text and returns the task to view mode. (FR-16)

If things go differently:
- 4a. The user confirms with empty or whitespace-only text: the app reverts to the original text and exits edit mode. (FR-17)
- 4b. The user presses Escape: the app discards the change and exits edit mode. (FR-18)

```mermaid
flowchart TD
  s1["Step 1: User double-clicks the task text or activates the Edit control"] --> s2["Step 2: The app enters edit mode, replacing the task text with an editable input pre-filled with the current text"]
  s2 --> s3["Step 3: User changes the text"]
  s3 --> s4["Step 4: User confirms by pressing Enter or moving focus away from the input"]
  s4 --> s5["Step 5: The app saves the new text and returns the task to view mode"]
  s4 -.-> x4a["Step 4a: The user confirms with empty or whitespace-only text"]
  s4 -.-> x4b["Step 4b: The user presses Escape"]
```

## User: filter tasks by status
When: a user wants to see only a subset of tasks.
Done when: the list shows only the tasks matching the selected filter.

1. User selects the Active, Completed or All filter tab. (FR-19)
2. The app shows only the tasks that match the selected tab. (FR-20, FR-21, FR-22)
3. User changes the tab to see a different subset. (FR-19)
4. The app updates the list to show only the tasks matching the new tab. (FR-20, FR-21, FR-22)

If things go differently:
- 2a. The All tab is selected and no tasks exist: the app shows "No tasks yet -- add one above!" (FR-26)
- 2b. The Active tab is selected and no active tasks exist: the app shows "No active tasks." (FR-27)
- 2c. The Completed tab is selected and no completed tasks exist: the app shows "No completed tasks." (FR-28)

```mermaid
flowchart TD
  s1["Step 1: User selects the Active, Completed or All filter tab"] --> s2["Step 2: The app shows only the tasks that match the selected tab"]
  s2 --> s3["Step 3: User changes the tab to see a different subset"]
  s3 --> s4["Step 4: The app updates the list to show only the tasks matching the new tab"]
  s2 -.-> x2a["Step 2a: The All tab is selected and no tasks exist"]
  s2 -.-> x2b["Step 2b: The Active tab is selected and no active tasks exist"]
  s2 -.-> x2c["Step 2c: The Completed tab is selected and no completed tasks exist"]
```

## User: delete a task
When: a user wants to remove a task permanently.
Done when: the task no longer appears in any filter tab.

1. User tabs to the Delete control for a task. (FR-24, FR-25)
2. User activates the Delete control. (FR-14)
3. The app removes the task from the list under all filter tabs. (FR-14)

```mermaid
flowchart TD
  s1["Step 1: User tabs to the Delete control for a task"] --> s2["Step 2: User activates the Delete control"]
  s2 --> s3["Step 3: The app removes the task from the list under all filter tabs"]
```

## Requirements not in any journey
- FR-23: persistence applies on every page load across all journeys; it has no dedicated journey step because it is a whole-app behaviour.
