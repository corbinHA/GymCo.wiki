## Users

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`full_name`|string(50)|not null|
|`hashed_password`|string.binary|not null|
|`email`|string(100)|not null, unique, indexed|
|`transaction_id`|integer| references: transaction.id|
|`address`|string(255)|not null|
|`city`|string(255)|not null|
|`state`|string(255)|not null|
|`zipcode`|numeric(7, 0)|not null|

## Transaction

|column name|data type|details|
|---|---|---|
|`item_id`|integer|not null, references: item.id|
|`user_id`|integer|not null, references: user.id|
|`amount`|integer|not null|
|`price`|numeric()|not null|
|`buy/return`|boolean|not null|

## Item

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`brand_id`|integer|not null, references: brand.id|
|`picture`|string(255)|not null|
|`size`|string(50)|not null|
|`color`|string(50)|not null|
|`price`|numeric(10, 0)|not null|
|`stock`|numeric(5, 0)|not null|

## Brand

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`full_name`|string(50)|not null|
|`logo`|string(255)|not null|

## Payment

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, references: user.id|
|`card_number`|numeric(16, 0)|not null|
|`card_security_number`|numeric(16, 0)|not null|
|`exp_date`|numeric(6, 0)|not null|
|`name_on_card`|string(255)|not null|


## Payment Address

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, references: user.id|
|`payment_id`|integer|not null, references: payment.id|
|`address`|string(255)|not null|
|`city`|string(255)|not null|
|`state`|string(255)|not null|
|`zipcode`|numeric(7, 0)|not null|

