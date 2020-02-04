# schema


## `users`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |     
| `profile_picture` | string | optional |     
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime  | not null |
| `updated_at` | datetime  | not null |

 - index on `username, unique: true`
 - index on `email, unique: true`
 - index on `session_token, unique: true`

## `products`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `launch_date` | datetime | not null |
| `title` | string | not null |
| `tagline` | string | not null |
| `desctription` | string | not null |
| `website` | string | not null |
| `thumbnail` | string | not null |
| `status` | string | not null |
| `youtube` | string | optional |
| `twitter` | string | optional |
| `hunter_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

+ `hunter_id` references `users`
+ index on `hunter_id`

## `reviews`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `reviewer_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |
| `title` | string | not null |
| `text` | string | not null |
| `parent_review` | integer | optional, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

 - `reviewer_id` references `users`  
 - `product_id` references `products`
 - `parent_review` references `reviews`
 - index on `reviewer_id`
 - index on `product_id`

## `upvotes`

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `upvotable_id` | integer | not null, indexed, foreign key |
| `upvotable_type` | string | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

 - `user_id` references `users`  
 - `upvotable_id` references `reviews, products`
 - index on `[:upvotable_id, :upvotable_type, :user_id], unique: true`

# join-tables

## `topics`
| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `product_id` | integer | not null, indexed, foreign key |  
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

 - `product_id` references `products`
 - index on `[:name, :product_id], unique: true`

## `makers` 

| column name | data type | details |
|---|---|---|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `product_id` | integer | not null, indexed, foreign key |  
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

 - `user_id` references `users`  
 - `product_id` references `products`
 - index on `[:product_id, :user_id], unique: true`