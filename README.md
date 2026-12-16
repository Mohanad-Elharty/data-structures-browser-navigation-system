
# Data Structures Assignment: Browser Navigation System

## Overview

In this assignment, you will build a simple Browser Navigation System using fundamental data structures.

The browser allows users to visit web pages, navigate backward and forward, and keep track of their browsing history.

You must implement the system using:

- **Stack:** To manage Back and Forward navigation.
- **Singly Linked List:** To store browsing history.

Your task is to implement the required classes and functions in `main.cpp`.

---

## 1. Stack Implementation

Implement an array-based Stack that stores strings.

The Stack has a maximum capacity of 100 elements.

You must implement the following functions:

| Function | Description |
|---|---|
| `Stack()` | Initializes an empty stack. |
| `push(value)` | Adds an element to the top of the stack. |
| `pop()` | Removes and returns the top element. |
| `peek()` | Returns the top element without removing it. |
| `isEmpty()` | Returns true if the stack is empty. |
| `isFull()` | Returns true if the stack is full. |

**Note:** `pop()` and `peek()` should return an empty string if the stack is empty. `push()` should not add an element if the stack is full.

---

## 2. Singly Linked List Implementation

Implement a Singly Linked List that stores strings.

You must implement the following functions:

| Function | Description |
|---|---|
| `LinkedList()` | Initializes an empty linked list. |
| `~LinkedList()` | Releases all dynamically allocated memory. |
| `insertAtEnd(value)` | Adds a new element at the end of the list. |
| `search(value)` | Returns true if the value exists in the list. |
| `display()` | Prints all elements in their insertion order. |
| `clear()` | Removes all elements and releases their memory. |

**Important:** The list must preserve the insertion order and allow duplicate values.

---

## 3. Browser Navigation System

Implement a Browser using:

- Two Stacks: `backStack` and `forwardStack`.
- One Singly Linked List: `history`.
- One string: `currentPage`.

### Required Functions

#### 1. `visitPage(string url)`

Visits a new page.

Requirements:
- If there is a current page, push it onto the Back Stack.
- Set the given URL as the current page.
- Clear the Forward Stack.
- Add the URL to the browsing history.

#### 2. `goBack()`

Navigates to the previous page.

Requirements:
- If the Back Stack is not empty:
  - Push the current page onto the Forward Stack.
  - Pop the top element from the Back Stack and make it the current page.
- If the Back Stack is empty, do nothing.

#### 3. `goForward()`

Navigates to the next page.

Requirements:
- If the Forward Stack is not empty:
  - Push the current page onto the Back Stack.
  - Pop the top element from the Forward Stack and make it the current page.
- If the Forward Stack is empty, do nothing.

#### 4. `getCurrentPage()`

Returns the URL of the currently opened page.

If no page is currently open, return an empty string.

#### 5. `displayHistory()`

Displays all visited pages in chronological order.

**Note:** Browsing history must include every visit, even if the same URL is visited multiple times.

#### 6. `searchHistory(string url)`

Checks whether a URL has ever been visited.

Returns:
- `true` if the URL exists in the browsing history.
- `false` otherwise.

#### 7. `clearHistory()`

Clears the browser's data and resets its state.

Requirements:
- Clear the browsing history.
- Clear the Back Stack.
- Clear the Forward Stack.
- Reset the current page to an empty string.

The browser must work normally after clearing its history.

---

## 4. Example Scenario

Consider the following sequence of operations:

```cpp
Browser browser;

browser.visitPage("google.com");
browser.visitPage("youtube.com");
browser.visitPage("github.com");

browser.goBack();
browser.goBack();

browser.visitPage("stackoverflow.com");
```

Expected state:

| Property | Value |
|---|---|
| Current Page | stackoverflow.com |
| Back Stack | google.com |
| Forward Stack | Empty |
| Browsing History | google.com, youtube.com, github.com, stackoverflow.com |

Notice that visiting a new page clears the Forward Stack, but does not remove previous visits from the browsing history.

---