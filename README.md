# Restaurant Order Management System — C++

A console-based restaurant management application built in C++ using custom data structures. It manages menu items, queues customer orders, transfers processed orders to a completed-order stack, and calculates sales revenue.

The project focuses on object-oriented programming, linked data structures, dynamic memory management and file I/O without relying on standard library containers for its core data structures.

## Features

- Load menu items from a comma-separated text file.
- Display, add, delete and reset menu items.
- Create customer orders containing multiple menu items.
- Process active orders in first-in, first-out (FIFO) order.
- Cancel active orders by order ID.
- Display active and completed orders.
- Calculate revenue by summing completed order totals.
- Export completed orders to a text file.
- Provide a menu-export method at the class level (not currently exposed through the console interface).

## Architecture

```mermaid
flowchart TD
    A[Menu input file] --> B[DynamicArrayList]
    B --> C[MenuItem objects]
    B --> D[Order containing selected items]
    D --> E[ActiveOrderQueue - FIFO]
    E -->|Process next order| F[CompletedOrderStack - LIFO]
    F --> G[Revenue calculation]
    F --> H[Completed orders text file]
```

### Classes

| Class | Responsibility |
| --- | --- |
| `MenuItem` | Stores item ID, name, description and price. |
| `DynamicArrayList` | Owns a dynamically allocated array of menu items; supports resizing, copying, deletion and file I/O. |
| `Order` | Stores order ID, customer name and an independently copied list of ordered items; calculates the order total. |
| `ActiveOrderQueue` | Implements a singly linked FIFO queue with front and back pointers. |
| `CompletedOrderStack` | Implements a singly linked LIFO stack with a top pointer and supports revenue calculation and export. |

### Data structures and complexity

| Operation | Complexity |
| --- | --- |
| Array indexed access | O(1) |
| Append menu item | Amortized O(1); O(n) when resizing |
| Delete menu item by ID | O(n) |
| Reset menu | O(n) |
| Queue insertion/removal (node links) | O(1) |
| Cancel order by ID | O(q) |
| Queue size | O(q) |
| Stack push/pop (node links) | O(1) |
| Calculate completed-order revenue | O(c + k) |

Here, n is the number of menu items, q the number of active orders, c the number of completed orders and k the total number of items in completed orders. Node insertion and removal complexities describe the structural operations only: copying or destroying an order also incurs work proportional to its item storage, and string copying has its own cost.

The dynamic array defaults to a capacity of 10; the main menu list starts at 20. Capacity doubles when additional storage is required. Queue and stack nodes store `Order` objects by value. Copy constructors for the array, order and stack support independent copies; destructors release the owned array or linked nodes.

## Technologies and concepts

- C++ and the standard library (`iostream`, `fstream`, `string`, `cassert`)
- Object-oriented programming and encapsulation
- Class composition and private nested node classes
- Custom dynamic arrays, singly linked queues and stacks
- Constructors, copy constructors and destructors
- Pointers, references and dynamic allocation
- Operator overloading (`operator<<`)
- Const-correct interfaces and header guards
- Text-file input/output
- Documented method preconditions and postconditions

## Project structure

```text
.
├── main.cpp
├── ActiveOrderQueue.cpp
├── ActiveOrderQueue.h
├── CompletedOrderStack.cpp
├── CompletedOrderStack.h
├── DynamicArrayList.cpp
├── DynamicArrayList.h
├── MenuItem.cpp
├── MenuItem.h
├── Order.cpp
├── Order.h
├── menu.txt                 # Required input file; create if absent
└── README.md
```

`completed_orders.txt` is generated when the export option succeeds.

## Getting started

### Requirements

A C++ compiler such as GCC or Clang, and a terminal. No third-party libraries are required by the supplied source.

### Configure file paths

The original `main.cpp` uses absolute Windows paths. Before running on another computer, change the input and output stream paths to local files, for example:

```cpp
ifstream file("menu.txt");
```

In option 10 of `displayOptions`, use:

```cpp
ofstream file("completed_orders.txt");
```

These are suggested setup changes, not changes already applied to the original source.

### Prepare input data

Create `menu.txt` in the working directory if it does not already exist. Each record follows the format `id,name,description,price`, without a header row. Example:

```text
1,Burger,Grilled beef burger,8.50
2,Fries,Potato fries,3.00
3,Salad,Fresh vegetable salad,6.00
```

Use sequential IDs matching the array positions in the current implementation. Avoid embedded commas in names and descriptions.

### Build and run

From the directory containing the source files:

```bash
g++ -std=c++11 main.cpp ActiveOrderQueue.cpp CompletedOrderStack.cpp DynamicArrayList.cpp MenuItem.cpp Order.cpp -o restaurant_system
./restaurant_system
```

On Windows, use `restaurant_system.exe` (or `./restaurant_system.exe` in PowerShell). The command includes all six supplied implementation files; compilation has not been tested against the original repository.

## Console interface

```text
--- Restaurant Order Management System ---
1. Display Menu
2. Add Menu Item
3. Delete Menu Item
4. Reset Menu
5. Add New Order
6. Process next Order
7. Display Orders
8. Delete Order
9. Calculate Total Amount of Sold Orders
10. Save Completed Orders to File
11. Exit
Enter your choice:
```

For example, choose option 5, enter a customer name, then select items 1 and 2 and enter 0 to finish. Option 6 transfers the oldest active order to the completed-order stack. Option 7 displays both collections; option 10 exports completed orders. With the sample menu above, this order has a calculated total of $11.50.

## Current limitations and improvements

- Replace machine-specific absolute file paths with portable relative paths.
- Generate stable unique menu and order IDs independently of collection size.
- Look up menu items by actual ID rather than by array index; validate numeric input and handle invalid selections without terminating the application.
- Print the returned revenue in the console's revenue option (the calculation is implemented but the current caller discards its result).
- Display completed orders with the appropriate status rather than the shared `Pending` label.
- Expose menu saving through the console and use a consistent import/export format that preserves descriptions.
- Fix menu loading when resizing: the current loader updates the list size only at the end, so resizing may not preserve previously loaded records.
- Complete or disable copy-assignment operations for classes that own raw pointers, and define safe copying behavior for the active-order queue.
- Add tests for empty collections, resizing, copying, cancellation and file errors.

This repository is a small, file-based C++ application demonstrating core programming and data structure concepts, not a production point-of-sale system.

## Authors

- Elise Trad
- Maya Halabi — [GitHub](https://github.com/mayahalabi)

