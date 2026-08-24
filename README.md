# My lab Spring MVC for Rest API

A robust, production-ready RESTful API built with **Java** and **Spring Boot** to manage library operations, including book inventories, registered members, and book borrowing/returning workflows.

## 🛠️ Technologies Used

* **Language:** Java 17
* **Framework:** Spring Boot / Spring MVC
* **Persistence:** Spring Data JPA / Hibernate
* **Database:** PostgreSQL / MySQL
* **Architecture:** Controller-Service-Model Pattern (RESTful)

## 🚀 Architecture and Features

Architecture for this study
* Model: Handles the data structure and business logic (entities/JavaBeans).

* View: Generates the user interface and HTML (using Thymeleaf).

* Controller: Handles HTTP requests, processes services, updates the Model, and returns the View.

Other features for this study
* Server-side form validation with **Jakarta Validation**.

- **📖Book Management:** Complete CRUD operations for books in the catalog.
- **👤 Member Management:** Complete CRUD operations for library members.
- **🔄 Borrow & Return System:**
   - Automated calculation of borrow date and due date (14-day loan period).
   - Tracking of active borrowing records and return status updates.
- **📊 Structured Logging:** Embedded SLF4J logging across all endpoint interactions for auditability and monitoring.

## ⚙️ How to Run the Project

1. **Clone the repository:**
   ```bash
   git clone https://github.com/miuuel/restapi.git
   ./mvnw clean package
   ./mvnw spring-boot:run
## 🚀 API Endpoints Summary

Base URL: `/api`

### 📚 Books (`/api/books`)

| Method | Endpoint | Description | Response Status |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/books` | Retrieve all books in the library | `200 OK` |
| `GET` | `/api/books/{id}` | Get details of a specific book by ID | `200 OK` / `404 Not Found` |
| `POST` | `/api/books` | Add a new book to the inventory | `201 Created` |
| `PUT` | `/api/books/{id}` | Update an existing book's details | `200 OK` / `404 Not Found` |
| `DELETE` | `/api/books/{id}` | Remove a book from the catalog | `204 No Content` / `404 Not Found` |

### 👤 Members (`/api/members`)

| Method | Endpoint | Description | Response Status |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/members` | Retrieve all registered members | `200 OK` |
| `GET` | `/api/members/{id}` | Get member details by ID | `200 OK` / `404 Not Found` |
| `POST` | `/api/members` | Register a new member | `201 Created` |
| `PUT` | `/api/members/{id}` | Update member details | `200 OK` / `404 Not Found` |
| `DELETE` | `/api/members/{id}` | Remove a member | `204 No Content` / `404 Not Found` |

### 🔄 Borrowing Operations

| Method | Endpoint | Description | Response Status |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/borrowing-records` | List all borrowing records | `200 OK` |
| `POST` | `/api/borrow` | Issue a book to a member (auto-sets 14-day due date) | `201 Created` |
| `PUT` | `/api/return/{recordId}` | Process a book return for a given record ID | `200 OK` |

---

Test the Endpoints:
Open cURL, Postman, or Insomnia and send requests to http://localhost:8080/api/books.