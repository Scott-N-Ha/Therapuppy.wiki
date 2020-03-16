## `Users Collection`

Key Name | Data Type | Details
:---:|:---:|:---
`id` | int | not null
`username` | str | not null, length: 5-24
`email` | str | not null
`password` | str | not null, length: 6-24
`first_name` | str | not null
`last_name` | str | not null
`is_owner` | bool | not null
`address_1` | str | not null
`address_2` | str | not null
`city` | str | not null
`state` | str | not null
`zip` | int | not null, length: 5
`created_at` | date | not null

## `Puppies Collection`

Key Name | Data Type | Details
:---:|:---:|:---
`id` | int | not null
`owner_id` | int | not null, foreign key
`breed_id` | int | not null, foreign key
`ear_type_id` | int | not null, foreign key
`name` | str | not null
`age` | int | not null, value: > 0
`size` | str | not null
`fluffy_rating` | int | not null, value: 1-5
`sex` | char | not null, value: M or F
`nature_rating` | int | not null, value: 1-10
`price` | float | not null, value: > 0
`created_at` | date | not null

## `Breeds Collection`

Key Name | Data Type | Details
:---:|:---:|:---
`id` | int | not null
`name` | str | not null
`description` | str | not null
`created_at` | date | not null

## `Ear Types Collection`

Key Name | Data Type | Details
:---:|:---:|:---
`id` | int | not null
`name` | str | not null
`description` | str | not null
`created_at` | date | not null

## `Bookings Collection`

Key Name | Data Type | Details
:---:|:---:|:---
`id` | int | not null
`owner_id` | int | not null, foreign key
`renter_id` | int | not null, foreign key
`puppy_id` | int | not null, foreign key
`status_id` | int | not null, foreign key
`date` | date | not null
`time_start` | date | not null
`duration` | int | not null, value: > 0
`time_stop` | date | not null
`total_cost` | float | not null
`created_at` | date | not null

## `Status Collection`

Key Name | Data Type | Details
:---:|:---:|:---
`id` | int | not null
`name` | str | not null
`created_at` | date | not null
