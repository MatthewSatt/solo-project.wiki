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
| address     |  varchar  |     Not null |
| city        |  integer  |     Not null |
| state       |  integer  |     Not null |
| latitude    |  decimal  |     Not null |
| longitude   |  decimal  | Not null     |
| name        |  varchar  | Not null     |
| description |  varchar(255)  |  Not null    |
| price       |  varchar  |  Not null    |
| creatdeAt   |  varchar  |     Not null |
| updatedAt   |  varchar  |     Not null |

## Images

| Column Name | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          | integer.  | PK not null  |
| rentalId    |  integer  | Fk, Not null |
| url         |  varchar  |     Not null |
| creatdeAt      | varchar|     Not null |
| updatedAt      | varchar|     Not null |