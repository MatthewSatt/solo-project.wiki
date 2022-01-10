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

## notebook

---

| Column Name | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          |  integer  | PK, Not null |
| userId      |  integer  | FK  Not null |
| title       |  varchar  |     Not null |
| createdeAt   | timestamp  |     Not null |
| updatedAt   |  timestamp  |     Not null |

## notes

| Column Name | Data Type |  Constraints |
| :---------- | :-------: | -----------: |
| id          | integer   | PK not null  |
| userId      |  integer  | Fk, Not null |
| notebookId  |  integer  | Fk, Not null |
| title       |  varchar  |     Not null |
| content     |  varchar  |     Not null |
| createdAt      | varchar|     Not null |
| updatedAt      | varchar|     Not null |