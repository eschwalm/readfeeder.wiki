# Schema

## users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
username        | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique

## collections
column name | data type | details
------------|-----------|-----------------------
id          | integer   | not null, primary key
user_id | integer  | not null, foreign_key, indexed
title   | string   | not null

## feeds
column name | data type | details
------------|-----------|-----------------------
id          | integer   | not null, primary key
url          | string   | not null
title       | string    | not null
category | string

## articles
column name | data type | details
------------|-----------|-----------------------
id          | integer   | not null, primary key
feed_id       | integer    | not null, indexed, foreign key
title     | string    | not null
body     | string    | not null
published     | date    | not null
url   | string   | not null



