# Database Schema

## **users**

| column name | data type | details |
| ----------- | --------- | ------- |
| id          | integer   | not null, primary key |
| username    | string    | not null, indexed, unique |
| email | string | not null, indexed, unique |
| img_url | string | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## **photos**

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| img_url | string | not null |
| caption | string | not null |
| user_id | integer | not null, indexed, foreign key | 
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references users

## **likes**

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| user_id | integer | not null, indexed, foreign key |
| photo_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references users
* photo_id references photos
* index on [:user_id, :photo_id], unique: true

## **comments** 

| column name | data type | details |
| ----------- | --------- | ------- |
| id | integer | not null, primary key |
| body | string | not null |
| user_id | integer | not null, indexed, foreign key |
| photo_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* user_id references users
* photo_id references photos
* index on [:user_id, :photo_id], unique: true