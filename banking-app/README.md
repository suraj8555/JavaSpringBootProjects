# Banking App

A simple REST API for managing bank accounts, built with Spring Boot and MySQL. It supports creating and deleting accounts, deposits, withdrawals, transfers between accounts, and a per-account transaction history.

## Features

- Create, fetch (single or all) and delete accounts
- Deposit and withdraw money
- Transfer funds between two accounts
- Transaction history per account (`DEPOSIT`, `WITHDRAW`, `TRANSFER`), newest first
- Consistent JSON error responses through a global exception handler

## Tech Stack

- Java 17
- Spring Boot 3.2.5 (Web, Data JPA)
- Hibernate / JPA
- MySQL 8
- Maven (wrapper included)

## API Endpoints

Base path: `/api/accounts`

| Method | Endpoint                    | Description                    | Request body                                                     |
|--------|-----------------------------|--------------------------------|------------------------------------------------------------------|
| POST   | `/create`                   | Create an account              | `{"accountHolderName": "John Doe", "balance": 1000}`             |
| GET    | `/all`                      | List all accounts              | none                                                             |
| GET    | `/{id}`                     | Get one account                | none                                                             |
| PUT    | `/{id}/deposite`            | Deposit money                  | `{"amount": 500}`                                                |
| PUT    | `/{id}/withdraw`            | Withdraw money                 | `{"amount": 200}`                                                |
| POST   | `/transfer`                 | Transfer between two accounts  | `{"fromAccountId": 1, "toAccountId": 2, "amount": 150}`          |
| GET    | `/{accountId}/transactions` | Transaction history of account | none                                                             |
| DELETE | `/{id}`                     | Delete an account              | none                                                             |
