# Database Schema
## `users`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | primary key, not null |
| fullName       | varchar   | not null              |
| email          | varchar   | not null, unique      |
| hashedPassword | text      | not null              |
| bakingSkill    | varchar   | not null              |

## `locations`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| location    | varchar   | not null, unique      |
| locationName| varchar   | not null              |
| description | varchar   | not null              |

## `bookings`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| locationId  | integer   | foreign key, not null |
| timespan    | varchar   | not null              |

