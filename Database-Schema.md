# Users 
| Users          | data type     | details          |
|----------------|---------------|------------------|
| id             | integer       | PK NOT NULL      |
| username       | string(100)   | NOT NULL, unique |
| email          | string(100)   | NOT NULL, unique |
| hashedPassword | string.binary | NOT NULL         |

* Users Manuals

# Manuals
| Manuals     | data type  | details                          |
|-------------|------------|----------------------------------|
| id          | integer    | PK NOT NULL                      |
| title       | string(50) | NOT NULL.                        |
| userId      | integer    | FK references: Users.id NOT NULL |

* Manuals belongs to Users
* Manuals have many Stratagems

# Stratagems
| Stratagems  | data type   | details                          |
|-------------|-------------|----------------------------------|
| id          | integer     | PK NOT NULL                      |
| title       | string(200) | NOT NULL                         |
| text        | string      |                                  |
| imageUrl    | string      |                                  |
| manualId    | integer     | FK references: Manuals.id NOT NULL |

* Stratagems belongs to Manuals