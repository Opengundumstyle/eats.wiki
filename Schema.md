# Postgres Database Schema

## `users`

|column name | data type | details|
|------------|-----------|--------|
|`id`        |integer    |not null, primary key|
|`username`  |string     |not null, indexed, unique|
|`email`     |string     |not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_many likes`


## `Business`

|column name | data type | details|
|------------|-----------|--------|
|`id`        |integer    |not null, primary key|
|`business_name`  |string     |not null, indexed, unique|
|`geolocation`  |string     |not null, indexed, unique|
|`email`     |string     |not null, indexed, unique|
|`phone`     |string     |not null, indexed, unique|



* index on `business_name`
* index on `email, unique: true`
* index on `phone, unique: true`
* `has_many reviews`



## `reviews`

|column name | data type | details|
|------------|-----------|--------|
|`id`        |integer    |not null, primary key|
|`user_id`        |integer    |not null, primary key|
|`business_id`    |integer    |not null, primary key|
|`title`        |string  |not null|
|`body`         |text    |not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* index on [business_id, :user_id], unique: true
* belongs_to user
* belongs_to business

## `likes`

|column name | data type | details|
|------------|-----------|--------|
|`id`        |integer    |not null, primary key|
|`user_id`        |integer    |not null, primary key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* index on [business_id, :user_id], unique: true
* belongs_to user
