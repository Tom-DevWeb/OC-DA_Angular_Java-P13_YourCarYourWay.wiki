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
    - [Reservation](#reservation)
    - [CarsReservations](#carsreservations)
    - [Roles](#roles)
- [Relationships](#relationships)
- [Database Diagram](#database-diagram)

## Introduction

## Database type

- **Database system:** PostgreSQL
## Table structure

### Threads

| Name           | Type         | Settings                                | References              | Note |
|----------------|--------------|-----------------------------------------|-------------------------|------|
| **id**         | INTEGER      | 🔑 PK, not null, unique, autoincrement  |                         |      |
| **userId**     | INTEGER      | not null                                | fk_Threads_userId_Users |      |
| **createdAt**  | TIMESTAMP    | not null                                |                         |      |
| **updatedAt**  | TIMESTAMP    | not null                                |                         |      |
| **title**      | VARCHAR(255) | not null                                |                         |      |
| **statusOpen** | BOOLEAN      | not null                                |                         |      | 


### MessagesThreads

| Name           | Type      | Settings          | References                            | Note |
|----------------|-----------|-------------------|---------------------------------------|------|
| **threadId**   | INTEGER   | 🔑 PK, not null   | fk_MessagesThread_threadId_Threads    |      |
| **messageId**  | INTEGER   | 🔑 PK, not null   | fk_MessagesThreads_messageId_Messages |      | 


### MessagesAsync

| Name        | Type         | Settings                               | References                    | Note |
|-------------|--------------|----------------------------------------|-------------------------------|------|
| **id**      | INTEGER      | 🔑 PK, not null, unique, autoincrement |                               |      |
| **userId**  | INTEGER      | not null                               | fk_MessagesAsync_userId_Users |      |
| **title**   | VARCHAR(255) | not null                               |                               |      |
| **content** | TEXT         | not null                               |                               |      | 


### Users

| Name                      | Type         | Settings                                 | References            | Note |
|---------------------------|--------------|------------------------------------------|-----------------------|------|
| **id**                    | INTEGER      | 🔑 PK, not null, unique, autoincrement   |                       |      |
| **firstName**             | VARCHAR(255) | not null                                 |                       |      |
| **lastName**              | VARCHAR(255) | not null                                 |                       |      |
| **password**              | VARCHAR(255) | not null                                 |                       |      |
| **email**                 | VARCHAR(255) | not null, unique                         |                       |      |
| **phone**                 | VARCHAR(15)  | null                                     |                       |      |
| **birthdate**             | DATE         | null                                     |                       |      |
| **stripeCustomerId**      | VARCHAR(255) | not null                                 |                       |      |
| **stripePaymentMethodId** | VARCHAR(255) | not null                                 |                       |      |
| **roleId**                | INTEGER      | not null                                 | fk_Users_roleId_Roles |      | 


### Messages

| Name          | Type      | Settings                                 | References               | Note |
|---------------|-----------|------------------------------------------|--------------------------|------|
| **id**        | INTEGER   | 🔑 PK, not null, unique, autoincrement   |                          |      |
| **message**   | TEXT      | not null                                 |                          |      |
| **createdAt** | TIMESTAMP | not null                                 |                          |      |
| **userId**    | INTEGER   | not null                                 | fk_Messages_userId_Users |      | 


### Agencies

| Name           | Type         | Settings                                 | References | Note |
|----------------|--------------|------------------------------------------|------------|------|
| **id**         | INTEGER      | 🔑 PK, not null, unique, autoincrement   |            |      |
| **address**    | VARCHAR(255) | not null                                 |            |      |
| **postalCode** | VARCHAR(255) | not null                                 |            |      |
| **city**       | VARCHAR(255) | not null                                 |            |      | 


### Cars

| Name                | Type         | Settings                                 | References                | Note |
|---------------------|--------------|------------------------------------------|---------------------------|------|
| **id**              | INTEGER      | 🔑 PK, not null, unique, autoincrement   |                           |      |
| **agenceId**        | INTEGER      | not null                                 | fk_Cars_agenceId_Agencies |      |
| **category**        | CAR_CATEGORY | not null                                 |                           |      |
| **modele**          | CAR_MODEL    | not null                                 |                           |      |
| **immatriculation** | VARCHAR(255) | not null, unique                         |                           |      | 


### Reservation

| Name          | Type         | Settings                               | References                       | Note |
|---------------|--------------|----------------------------------------|----------------------------------|------|
| **id**        | INTEGER      | 🔑 PK, not null, unique, autoincrement |                                  |      |
| **userId**    | INTEGER      | not null                               | fk_Reservation_userId_Users      |      |
| **agencyId**  | INTEGER      | not null                               | fk_Reservation_agencyId_Agencies |      |
| **startDate** | TIMESTAMP    | not null                               |                                  |      |
| **endDate**   | TIMESTAMP    | not null                               |                                  |      |
| **startCity** | VARCHAR(255) | not null                               |                                  |      |
| **endCity**   | VARCHAR(255) | not null                               |                                  |      |
| **price**     | SMALLINT     | not null                               |                                  |      | 


### CarsReservations

| Name              | Type     | Settings          | References                                    | Note |
|-------------------|----------|-------------------|-----------------------------------------------|------|
| **carId**         | INTEGER  | 🔑 PK, not null   | fk_CarsReservations_carId_Cars                |      |
| **reservationId** | INTEGER  | 🔑 PK, not null   | fk_CarsReservations_reservationId_Reservation |      | 


### Roles

| Name     | Type      | Settings                                 | References | Note |
|----------|-----------|------------------------------------------|------------|------|
| **id**   | INTEGER   | 🔑 PK, not null, unique, autoincrement   |            |      |
| **role** | ROLE      | not null                                 |            |      | 


## Relationships

- **MessagesThreads to Threads**: many_to_one
- **Threads to Users**: many_to_one
- **MessagesAsync to Users**: many_to_one
- **CarsReservations to Cars**: many_to_one
- **CarsReservations to Reservation**: many_to_one
- **Reservation to Users**: many_to_one
- **Cars to Agencies**: many_to_one
- **MessagesThreads to Messages**: one_to_one
- **Reservation to Agencies**: many_to_one
- **Users to Roles**: one_to_one
- **Messages to Users**: one_to_one

## Database Diagram

```mermaid
erDiagram
	MessagesThreads }o--|| Threads : references
	Threads }o--|| Users : references
	MessagesAsync }o--|| Users : references
	CarsReservations }o--|| Cars : references
	CarsReservations }o--|| Reservation : references
	Reservation }o--|| Users : references
	Cars }o--|| Agencies : references
	MessagesThreads ||--|| Messages : references
	Reservation }o--|| Agencies : references
	Users ||--|| Roles : references
	Messages ||--|| Users : references

	Threads {
		INTEGER id
		INTEGER userId
		TIMESTAMP createdAt
		TIMESTAMP updatedAt
		VARCHAR(255) title
		BOOLEAN statusOpen
	}

	MessagesThreads {
		INTEGER threadId
		INTEGER messageId
	}

	MessagesAsync {
		INTEGER id
		INTEGER userId
		VARCHAR(255) title
		TEXT content
	}

	Users {
		INTEGER id
		VARCHAR(255) firstName
		VARCHAR(255) lastName
		VARCHAR(255) password
		VARCHAR(255) email
		VARCHAR(15) phone
		DATE birthdate
		VARCHAR(255) stripeCustomerId
		VARCHAR(255) stripePaymentMethodId
		INTEGER roleId
	}

	Messages {
		INTEGER id
		TEXT message
		TIMESTAMP createdAt
		INTEGER userId
	}

	Agencies {
		INTEGER id
		VARCHAR(255) address
		VARCHAR(255) postalCode
		VARCHAR(255) city
	}

	Cars {
		INTEGER id
		INTEGER agenceId
		CAR_CATEGORY category
		CAR_MODEL modele
		VARCHAR(255) immatriculation
	}

	Reservation {
		INTEGER id
		INTEGER userId
		INTEGER agencyId
		TIMESTAMP startDate
		TIMESTAMP endDate
		VARCHAR(255) startCity
		VARCHAR(255) endCity
		SMALLINT price
	}

	CarsReservations {
		INTEGER carId
		INTEGER reservationId
	}

	Roles {
		INTEGER id
		ROLE role
	}
```
