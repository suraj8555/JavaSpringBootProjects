# Employee Management

A simple REST API for managing employee records, built with Spring Boot and MySQL. It provides basic CRUD operations: add, list, fetch, update and delete employees.

## Features

- Add a new employee
- List all employees
- Fetch an employee by ID
- Update an employee's name and address
- Delete an employee

## Tech Stack

- Java 17
- Spring Boot 3.2.5 (Web, Data JPA)
- Hibernate / JPA
- MySQL 8
- Maven (wrapper included)

## API Endpoints

Base path: `/employee`

| Method | Endpoint        | Description            | Request body                                    |
|--------|-----------------|------------------------|-------------------------------------------------|
| POST   | `/add`          | Add an employee        | `{"name": "John Doe", "address": "Pune"}`       |
| GET    | `/all`          | List all employees     | none                                            |
| GET    | `/{id}`         | Get one employee       | none                                            |
| PUT    | `/update/{id}`  | Update an employee     | `{"name": "John Doe", "address": "Mumbai"}`     |
| DELETE | `/delete/{id}`  | Delete an employee     | none                                            |
