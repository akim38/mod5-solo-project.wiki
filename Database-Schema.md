## `users`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userName      | string(55)| not null, unique               |
| hashedPassword| string    | not null                       |
| email         | string(55)| not null, unique               |

## `events`
| column name   | data type  | details                        |
|---------------|------------|--------------------------------|
| id            | integer    | not null, primary key          |
| userId        | integer    | not null                       |
| venueId       | integer    | not null                       |
| groupId       | integer    | not null                       |
| name          | string(55) | not null, unique               |
| date          | datetime   | not null                       |
| description   | text       | not null                       |
| image         | url        |                                |

## `venues`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| location      | string(55)| not null                       |
| city          | string(55)| not null                       |
| region        | string(55)| not null                       |

## `groups`
| column name   | data type  | details                        |
|---------------|------------|--------------------------------|
| id            | integer    | not null, primary key          |
| name          | string(55) | not null, unique               |
| description   | string(255)| not null                       |
| image         | url        |                                |

## `userGroups`
| column name   | data type  | details                        |
|---------------|------------|--------------------------------|
| id            | integer    | not null, primary key          |
| userId        | integer    | not null                       |
| groupId       | integer    | not null                       |



