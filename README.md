# Drellion CRUD API

A simple, lightweight RESTful API built with Node.js and Express. This project demonstrates basic CRUD (Create, Read, Update, Delete) operations for a product management system using in-memory storage.

## Features

*   **Create Products**: Add new items with name and price validation.
*   **Read Products**: Retrieve a list of all products or fetch details for a specific ID.
*   **Update Products**: Modify existing product information.
*   **Delete Products**: Remove products from the list.
*   **In-Memory Storage**: Data is stored in a local array (resets on server restart).

## Prerequisites

*   [Node.js](https://nodejs.org/) (v12 or higher recommended)

## Installation

1.  Navigate to the project directory.
2.  Install the required dependencies:

    ```bash
    npm install
    ```

## Usage

1.  Start the server:

    ```bash
    node index.js
    ```

2.  The API will be available at `http://localhost:3000`.

## API Endpoints

| Method | Endpoint        | Description             | Request Body Example                 |
| :----- | :-------------- | :---------------------- | :----------------------------------- |
| GET    | `/`             | API Health Check        | N/A                                  |
| GET    | `/products`     | Get all products        | N/A                                  |
| GET    | `/products/:id` | Get a specific product  | N/A                                  |
| POST   | `/products`     | Create a new product    | `{ "name": "Widget", "price": 25 }`  |
| PUT    | `/products/:id` | Update a product        | `{ "price": 30 }`                    |
| DELETE | `/products/:id` | Delete a product        | N/A                                  |

## Testing

An automated test script is included to verify all CRUD operations.

1.  Ensure the server is running (`node index.js`).
2.  Open a new terminal window.
3.  Run the test script:

    ```bash
    node test_crud.js
    ```