## Users

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`transaction_id`|integer| references: transaction.id|
|`full_name`|string(50)|not null|
|`hashed_password`|string.binary|not null|
|`email`|string(100)|not null, unique, indexed|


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
|`category_id`|integer|not null, references: category.id|
|`picture`|string(255)|not null|
|`size`|string(50)|not null|
|`color`|string(50)|not null|
|`price`|numeric(10, 0)|not null|
|`stock`|numeric(5, 0)|not null|


## Picture

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|

## Brand

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`full_name`|string(50)|not null|
|`logo`|string(255)|not null|

## Category

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`name`|string(50)|not null|


## Shipping 




## Payment

|column name|data type|details|
|---|---|---|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, references: user.id|




