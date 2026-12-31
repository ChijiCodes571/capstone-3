# EasyShop E-Commerce API & Storefront (Capstone 3)

EasyShop is an online shopping application built using **Java 17, Spring Boot, MySQL, HTML, CSS, and JavaScript**.

The project includes a backend API that manages products and categories, and a frontend website where users can browse the store.

## Features Implemented

### Phase 1: Categories

The following category features were added:

- `GET /categories` - Get all categories.
- `GET /categories/{id}` - Get a category by its ID.
- `GET /categories/{categoryId}/products` - Get all products in a category.
- `POST /categories` - Add a new category (Admin only).
- `PUT /categories/{id}` - Update a category (Admin only).
- `DELETE /categories/{id}` - Delete a category (Admin only).

**Input Validation:**

- Category names cannot be empty or blank.
- If the category name is blank, the API returns a `400 Bad Request` response.
- If a category cannot be found, the API returns a `404 Not Found` response.

### Phase 2: Products

- Fixed product search and filtering.
- Products can be searched by category and price.
- Admin users can add, update, and delete products.
- Fixed the issue where product stock changes were not being saved.

### Frontend Storefront

The project includes an EasyShop website built with HTML, CSS, and JavaScript.

- Displays the online store.
- Supports logged-in and logged-out users.
- Uses Mustache templates to display different parts of the website.
- Includes product images and the EasyShop logo.

## Project Structure

```text
capstone-3/
├── .github/                # GitHub settings and workflows
├── backend/                # Spring Boot API
│   ├── database/           # Database scripts
│   ├── src/                # Java source code
│   ├── mvnw / mvnw.cmd     # Maven wrapper
│   ├── openapi.yaml        # API documentation
│   └── pom.xml             # Maven settings
├── docs/
│   └── images/             # Project screenshots
├── frontend/               # EasyShop website
├── insomnia/               # API testing collection
├── .gitignore
└── README.md
```

## How to Run the Project

### 1. Set Up the Database

1. Open MySQL Workbench.
2. Find the EasyShop SQL script inside `backend/database/`.
3. Run the script to create the database and add sample data.
4. Check your database settings in `backend/src/main/resources/application.properties`.

### 2. Start the Backend

1. Open the `backend` folder in IntelliJ IDEA.
2. Make sure Java 17 is selected.
3. Run the main Spring Boot application.
4. The API should run at `http://localhost:8080`.

### 3. Open the Frontend

1. Open the `frontend` folder.
2. Run the website using a local web server.
3. Open the website in your browser.
4. Log in using one of the sample accounts to test the store.

## Testing

The API was tested using Insomnia.

The following were checked:

- Getting all categories.
- Getting a category by ID.
- Getting products by category.
- Adding, updating, and deleting categories.
- Checking that only admins can manage categories.
- Checking that blank category names are rejected.
- Testing product search and filtering.
- Checking that product stock updates are saved.

## Notes

- Shopping Cart and Profile features were not completed because they belong to Phase 3, which was not required for this project.
