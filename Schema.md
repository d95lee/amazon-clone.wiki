Database Schema

## `Users`
| **Column Name** |**Data Type**| **Details**                  |  
|:----------------|:----------|:-------------------------------|
| id              | bigint    | not null, primary key          |  
| email           | string    | not null, indexed, unique      |  
| password_digest | string    | not null                       | 
| session_token   | string    | not null, indexed, unique      |
| cart_id         | bigint    | not null, indexed, foreign_key |    
| created_at      | datetime  | not null                       |   
| updated_at      | datetime  | not null                       |   

+ index on email, session_token
+ unique true on email, session_token
+ foreign_key on cart
+ has_many :products
+ has_one :cart


## `Products`
|**Column Name**| **Data Type**| **Details**               |
|:------------|:----------|:-------------------------------|
| id          | bigint    | not null, primary key          |
| name        | string    | not null, indexed              |
| price       | bigint    | not null, indexed              |
| description | string    | not null                       |
| cart_id     | string    | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ index on name, price
+ has_many :users
+ has_many :reviews
+ belongs_to :cart


## `Cart_items`
| **Column Name** | **Data Type** | **Details**            |
|:------------|:----------|:-------------------------------|
| id          | bigint    | not null, primary key          |
| quantity    | bigint    | indexed, foreign_key           |
| user_id     | bigint    | not null, indexed, foreign_key |
| product_id  | bigint    | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ foreign_key on user
+ foreign_key on product
+ belongs_to :user
+ has_many :products


## `Reviews`
| **Column Name** | **Data Type** | **Details**            |
|:------------|:----------|:-------------------------------|
| id          | bigint    | not null, primary key          |
| content     | string    | not null, indexed              |
| user_id     | bigint    | not null, indexed, foreign_key |
| product_id  | bigint    | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

+ index on user 
+ foreign_key on user
+ belongs_to :user
+ belongs_to :product