## Users

---

|   Column Name  | Data Type |      Constraints |
| :------------- | :-------: | ---------------: |
| id             |  integer  |     PK, Not null |
| username       |  varchar  |         Not null |
| email          |  varchar  | unique, Not null |
| hashedPassword |  varchar  |         Not null |
| creatdeAt      |  varchar  |         Not null |
| updatedAt      |  varchar  |         Not null |

## Rentals

---

| Column Name | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          |  integer  | PK, Not null |
| userId      |  integer  | FK  Not null |
| address     |  varchar  | PK, Not null |
| city        |  integer  | PK, Not null |
| state       |  integer  | PK, Not null |
| latitude    |  decimal  | PK, Not null |
| longitude   |  decimal  | Not null |
| name        |  description  |         Not null |
| hashedPassword |  varchar  |         Not null |

## Tasks

| Column Name | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          |  integer  | PK, Not null |
| description |  varchar  |     Not null |
| listId      |  integer  | FK, Not null |
| userId      |  integer  | FK, Not null |
| dueAt       | timestamp |              |