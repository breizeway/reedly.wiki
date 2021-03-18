**Table of Contents**
- [Visual Database Scheme](#visual-database-scheme)
- [Tables](#tables)
  - [`users`](#users)
  - [`feeds`](#feeds)
  - [`feeds_sources`](#feeds_sources)
  - [`sources`](#sources)
  - [`read_articles`](#read_articles)

## Visual Database Scheme
[DrawSQL](https://drawsql.app/a-a-7/diagrams/readly)

## Tables
### `users`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| fist_name | varchar(50) | not null |
| last_name | varchar(50) | not null |
| email | varchar(100) | not null, unique |
| username | varcher(50) | not null, unique |
| hashed_password | varchar(500) | not null |
| profile_picture | varchar(500) |  |
<br/>

### `feeds`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| feed_name | varchar(50) | not null |
| user_id | integer | not null, foreign key (references `users`) |
<br/>

### `feeds_sources`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| feed_id | integer | not null, foreign key (references `feeds`) |
| source_id | integer | not null, foreign key (references `sources`) |
<br/>

### `sources`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| source_url | varchar(500) | not null |
| user_id | integer | not null, foreign key (references `users`) |
<br/>

### `read_articles`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key (references `users`) |
| article_url | integer | not null |
