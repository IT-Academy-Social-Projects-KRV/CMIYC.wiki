## General rules:
### 1.1 If URI returns collection of resources:
- **/users** - returns all users

### 1.2 If URI returns single resource:
- **/users/{userId}** - returns one user by id

### 1.3 If you need subcollection of resource, use naming like this:
- **/users/{userId}/products** - returns products of one user;
- **/users/{userId}/products/{productId}** - returns one product of one user;

### 1.4 Use meaningful name for APIs, do not just use **/api** for everything. For example, if your server works with users and products, create two APIs:
- /user-api
- /product-api

## Best practices:

### 2.1 Don't use verbs for methods that just returns resource. Use nouns instead. For example:
- Instead of **/user-api/get-users** use **/user-api/users**

### 2.2 Use simple verb for methods that changes something on server. For example:
- HTTP POST **/user-api/users/register** - register new user

### 2.3 Use forward slash **(/)** to indicate hierarchical relationships
- Instead of **/user-products/{userId}** use **/users/{userId}/products**

### 2.4 Use dashes **(-)** to improve readability of URIs. Do not use:
- **/userApi**
- **/userAPI**
- **/user_API**
>
- Use **/user-api** instead

### 2.5 DO NOT use underscores **(_)** or uppercase letters:
- **/user_management** - bad
- **/userAPI** - wrong
- **/user api** - ???

### 2.6 Never use CRUD function names in URIs (create / read / update / delete)
- HTTP POST **/users/create** - bad
- HTTP POST **/users** - good
>
- HTTP POST **/users/delete** or **/users/{userId}/delete** - bad
- HTTP DELETE **/users/{userId}** - good
>
- HTTP POST **/users/{userId}/update** - bad
- HTTP PUT **/users/{userId}** - good

### 2.7 Use query component to filter URI collection, do not create new APIs for this
- **/user-api/users/females** - wrong
- **/user-api/users?sex=female** - ok
>
- **/user-api/users-older-than/{minAge}** - bad
- **/user-api/users?minAge={minAge}** - good


