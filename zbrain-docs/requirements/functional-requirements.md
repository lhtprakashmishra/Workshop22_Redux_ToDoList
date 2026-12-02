# Functional requirements: Watch Store and Todo List

## Purpose
The workspace holds two independent single-page applications. The Watch Store lets a shopper browse products and manage a cart. The Todo List lets a user add, complete, edit, filter and delete personal tasks.

## Users
| User type | What they do in the app |
| --- | --- |
| Shopper | Browses products, adds items to the cart, and removes items from the cart in the Watch Store. |
| User | Adds, completes, edits, filters and deletes tasks in the Todo List. |

## Terms
| Term | Meaning |
| --- | --- |
| Cart | The list of products a shopper has chosen to buy, stored across page refreshes. |
| Todo | A single task with a text description and a completed state. |
| Active todo | A todo whose completed state is false. |
| Completed todo | A todo whose completed state is true. |
| Filter tab | One of three views: All, Active or Completed, which controls which todos the list shows. |
| Edit mode | The state a todo enters when the user starts changing its text. |

## Requirements

### Product listing
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-01 | When the shopper opens the product listing page, the app must fetch and display the product catalogue. | The shopper opens the listing page and sees product cards with a title, image, truncated description, price and rating. | S1 |
| FR-02 | While the product catalogue is loading, the app must show a loading indicator. | A loading message appears between the page load and the first product cards rendering. | S1 |
| FR-03 | When the shopper clicks Add to Cart on a product, the app must add that product to the cart. | The shopper clicks Add to Cart on a product. The cart count in the navbar increases by one. | S1 |

### Cart
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-04 | When the shopper opens the cart page, the app must list every product in the cart with its title, image and price. | The cart page shows each added product with its title, image and price. | S1 |
| FR-05 | When the shopper clicks Remove on a cart item, the app must remove that product from the cart. | The shopper clicks Remove on a product. That product no longer appears in the cart list. | S1 |
| FR-06 | When the cart is empty, the app must show a message that the cart is empty. | The shopper opens the cart with no items added. The page shows "Your cart is currently empty." | S1 |
| FR-07 | The app must persist the cart contents across page refreshes using the browser's local storage. | The shopper adds two products and refreshes the page. Both products are still in the cart. | S1 |

### Navbar
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-08 | The app must show a navbar on every page with a link to the product listing and a cart icon. | Both the product listing page and the cart page show the navbar with a home link and a cart icon. | S1 |
| FR-09 | The app must show the number of items in the cart on the cart icon whenever the cart holds at least one item. | The shopper adds three products. The cart icon shows a badge with the number 3. | S1 |

### Add a todo
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-10 | When the user submits a non-empty task text, the app must add that task to the list. | The user types "Buy milk" and submits. The list gains a new task with the text "Buy milk" and a completed state of false. | S1 |
| FR-11 | When the user attempts to submit an empty or whitespace-only task text, the app must not add a task. | The user submits an empty input. No new task appears in the list. | S1 |
| FR-12 | When the user presses Enter in the task input, the app must submit the task. | The user types "Walk the dog" and presses Enter. The task is added and the input clears. | S2 |

### Complete a todo
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-13 | When the user clicks on a task's text, the app must toggle its completed state. | A task with completed false shows no strikethrough. After the user clicks its text, it shows a strikethrough. Clicking again removes the strikethrough. | S1 |

### Delete a todo
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-14 | When the user activates the Delete control on a task, the app must remove that task from the list. | The user activates Delete on a task. That task no longer appears in any filter tab. | S1 |

### Edit a todo
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-15 | When the user double-clicks a task's text or activates its Edit control, the app must enter edit mode for that task. | The user double-clicks a task. An editable input field replaces the task text, pre-filled with the current text. | S2 |
| FR-16 | When the user confirms an edit with a non-empty text, the app must save the new text and exit edit mode. | The user changes "Buy milk" to "Buy oat milk" and confirms. The task shows "Buy oat milk" in view mode. | S2 |
| FR-17 | When the user confirms an edit with an empty or whitespace-only text, the app must revert to the original text and exit edit mode. | The user clears the edit field and confirms. The task text returns to its value before editing. | S2 |
| FR-18 | When the user presses Escape during an edit, the app must discard the change and exit edit mode. | The user changes the text and presses Escape. The task shows its original text. | S2 |

### Filter todos
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-19 | The app must show three filter tabs: All, Active and Completed. The default tab is All. | On first load the All tab is selected and all tasks are visible. | S2 |
| FR-20 | When the user selects the All tab, the app must show all tasks regardless of their completed state. | The list shows active and completed tasks together. | S2 |
| FR-21 | When the user selects the Active tab, the app must show only tasks whose completed state is false. | Only tasks without a strikethrough are listed. | S2 |
| FR-22 | When the user selects the Completed tab, the app must show only tasks whose completed state is true. | Only tasks with a strikethrough are listed. | S2 |

### Todo persistence
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-23 | The app must persist all todos across page refreshes using the browser's local storage under the key "todos". | The user adds two tasks and refreshes the page. Both tasks are still in the list with their completed states unchanged. | S2 |

### Keyboard accessibility for the todo list
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-24 | The user must be able to reach the Edit and Delete controls for every task using the Tab key alone. | The user tabs through the page. Focus reaches the Edit and Delete controls for each task in turn. | S2 |
| FR-25 | Every interactive control in the todo list must have an accessible label that describes its purpose. | A screen reader announces "Delete Buy milk" when focus is on the Delete control for the "Buy milk" task, and "Edit Buy milk" for its Edit control. | S2 |

### Empty states for the todo list
| FR id | Requirement | Acceptance criteria | Source |
| --- | --- | --- | --- |
| FR-26 | When the All tab is selected and no tasks exist, the app must show the message "No tasks yet -- add one above!". | The user has not added any tasks and the All tab is active. The message "No tasks yet -- add one above!" appears in place of the list. | S2 |
| FR-27 | When the Active tab is selected and no active tasks exist, the app must show the message "No active tasks." | All tasks are completed and the user selects the Active tab. The message "No active tasks." appears. | S2 |
| FR-28 | When the Completed tab is selected and no completed tasks exist, the app must show the message "No completed tasks." | No task has been completed and the user selects the Completed tab. The message "No completed tasks." appears. | S2 |

## Must never
- The app must never add a task to the todo list when the submitted text is empty or contains only whitespace. (S1)
- The app must never save an empty or whitespace-only text as the result of an inline edit. (S2)

## Out of scope
None, because the request and the existing code define the full scope of both applications.

## Open questions
| Id | Question | Changes | Who answers | Answer | Date |
| --- | --- | --- | --- | --- | --- |
| Q1 | Should duplicate products be allowed in the cart, or is each product limited to one entry? | FR-03 | Product owner | Open | 2026-12-02 |

## Sources
- S1: The request, 2026-12-02: existing code read-only review of the Watch Store (ecommerce/) and Todo List (todolist/) applications.
- S2: The request, 2026-12-02: "Requested enhancements: Edit tasks, Filter tabs, localStorage persistence, Keyboard accessibility, Empty states."
