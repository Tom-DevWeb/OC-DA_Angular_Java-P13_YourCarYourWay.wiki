# P13_UML_Diagram documentation
## Summary

- [Introduction](#introduction)
- [Database Type](#database-type)
- [Table Structure](#table-structure)
	- [Threads](#threads)
	- [MessagesThreads](#messagesthreads)
	- [MessagesAsync](#messagesasync)
	- [Users](#users)
	- [Messages](#messages)
	- [Agencies](#agencies)
	- [Cars](#cars)
	- [Reservations](#reservations)
	- [CarsReservations](#carsreservations)
	- [Roles](#roles)
- [Relationships](#relationships)
- [Database Diagram](#database-diagram)

## Introduction

## Database type

- **Database system:** PostgreSQL
## Table structure

### Threads

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **id** | INTEGER | 🔑 PK, not null, unique, autoincrement |  | |
| **userId** | INTEGER | not null | fk_Threads_userId_Users | |
| **createdAt** | TIMESTAMP | not null |  | |
| **updatedAt** | TIMESTAMP | not null |  | |
| **title** | VARCHAR(255) | not null |  | |
| **statusOpen** | BOOLEAN | not null, default: TRUE |  | | 


### MessagesThreads

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **threadId** | INTEGER | 🔑 PK, not null | fk_MessagesThread_threadId_Threads | |
| **messageId** | INTEGER | 🔑 PK, not null | fk_MessagesThreads_messageId_Messages | | 


### MessagesAsync

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **id** | INTEGER | 🔑 PK, not null, unique, autoincrement |  | |
| **userId** | INTEGER | not null | fk_MessagesAsync_userId_Users | |
| **title** | VARCHAR(255) | not null |  | |
| **content** | TEXT | not null |  | | 


### Users

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **id** | INTEGER | 🔑 PK, not null, unique, autoincrement |  | |
| **firstName** | VARCHAR(255) | not null |  | |
| **lastName** | VARCHAR(255) | not null |  | |
| **password** | VARCHAR(255) | not null |  | |
| **email** | VARCHAR(255) | not null, unique |  | |
| **phone** | VARCHAR(15) | null |  | |
| **birthdate** | DATE | null |  | |
| **stripeCustomerId** | VARCHAR(255) | not null |  | |
| **stripePaymentMethodId** | VARCHAR(255) | not null |  | |
| **roleId** | INTEGER | not null | fk_Users_roleId_Roles | | 


### Messages

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **id** | INTEGER | 🔑 PK, not null, unique, autoincrement |  | |
| **message** | TEXT | not null |  | |
| **createdAt** | TIMESTAMP | not null |  | |
| **updatedAt** | TIMESTAMP | not null |  | |
| **userId** | INTEGER | not null | fk_Messages_userId_Users | | 


### Agencies

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **id** | INTEGER | 🔑 PK, not null, unique, autoincrement |  | |
| **address** | VARCHAR(255) | not null |  | |
| **postalCode** | VARCHAR(255) | not null |  | |
| **city** | VARCHAR(255) | not null |  | | 


### Cars

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **id** | INTEGER | 🔑 PK, not null, unique, autoincrement |  | |
| **agenceId** | INTEGER | not null | fk_Cars_agenceId_Agencies | |
| **acrissCode** | CHAR(4) | not null |  | |
| **immatriculation** | VARCHAR(255) | not null, unique |  | | 


### Reservations

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **id** | INTEGER | 🔑 PK, not null, unique, autoincrement |  | |
| **userId** | INTEGER | not null | fk_Reservation_userId_Users | |
| **agencyId** | INTEGER | not null | fk_Reservation_agencyId_Agencies | |
| **startDate** | TIMESTAMP | not null |  | |
| **endDate** | TIMESTAMP | not null |  | |
| **startCity** | VARCHAR(255) | not null |  | |
| **endCity** | VARCHAR(255) | not null |  | |
| **price** | SMALLINT | not null |  | | 


### CarsReservations

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **carId** | INTEGER | 🔑 PK, not null | fk_CarsReservations_carId_Cars | |
| **reservationId** | INTEGER | 🔑 PK, not null | fk_CarsReservations_reservationId_Reservation | | 


### Roles

| Name        | Type          | Settings                      | References                    | Note                           |
|-------------|---------------|-------------------------------|-------------------------------|--------------------------------|
| **id** | INTEGER | 🔑 PK, not null, unique, autoincrement |  | |
| **role** | ROLE | not null |  | | 


## Relationships

- **MessagesThreads to Threads**: many_to_one
- **Threads to Users**: many_to_one
- **MessagesAsync to Users**: many_to_one
- **CarsReservations to Cars**: many_to_one
- **CarsReservations to Reservations**: many_to_one
- **Reservations to Users**: many_to_one
- **Cars to Agencies**: many_to_one
- **MessagesThreads to Messages**: one_to_one
- **Reservations to Agencies**: many_to_one
- **Users to Roles**: one_to_one
- **Messages to Users**: one_to_one

## Database Diagram

```mermaid
erDiagram
    MessagesThreads }o--|| Threads : FK_threadId→PK_id
    Threads }o--|| Users : FK_userId→PK_id
    MessagesAsync }o--|| Users : FK_userId→PK_id
    CarsReservations }o--|| Cars : FK_carId→PK_id
    CarsReservations }o--|| Reservations : FK_reservationId→PK_id
    Reservations }o--|| Users : FK_userId→PK_id
    Cars }o--|| Agencies : FK_agenceId→PK_id
    MessagesThreads ||--|| Messages : FK_messageId→PK_id
    Reservations }o--|| Agencies : FK_agencyId→PK_id
    Users ||--|| Roles : FK_roleId→PK_id
    Messages ||--|| Users : FK_userId→PK_id

    Threads {
        INTEGER id PK
        INTEGER userId FK
        TIMESTAMP createdAt
        TIMESTAMP updatedAt
        VARCHAR(255) title
        BOOLEAN statusOpen
    }
    MessagesThreads {
        INTEGER threadId PK, FK
        INTEGER messageId PK, FK
    }
    MessagesAsync {
        INTEGER id PK
        INTEGER userId FK
        VARCHAR(255) title
        TEXT content
    }
    Users {
        INTEGER id PK
        VARCHAR(255) firstName
        VARCHAR(255) lastName
        VARCHAR(255) password
        VARCHAR(255) email
        VARCHAR(15) phone
        DATE birthdate
        VARCHAR(255) stripeCustomerId
        VARCHAR(255) stripePaymentMethodId
        INTEGER roleId FK
    }
    Messages {
        INTEGER id PK
        TEXT message
        TIMESTAMP createdAt
        TIMESTAMP updatedAt
        INTEGER userId FK
    }
    Agencies {
        INTEGER id PK
        VARCHAR(255) address
        VARCHAR(255) postalCode
        VARCHAR(255) city
    }
    Cars {
        INTEGER id PK
        INTEGER agenceId FK
        CHAR(4) acrissCode
        VARCHAR(255) immatriculation
    }
    Reservations {
        INTEGER id PK
        INTEGER userId FK
        INTEGER agencyId FK
        TIMESTAMP startDate
        TIMESTAMP endDate
        VARCHAR(255) startCity
        VARCHAR(255) endCity
        SMALLINT price
    }
    CarsReservations {
        INTEGER carId PK, FK
        INTEGER reservationId PK, FK
    }
    Roles {
        INTEGER id PK
        ROLE role
    }
```