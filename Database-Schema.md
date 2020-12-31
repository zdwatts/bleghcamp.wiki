## Database Schema

PostgreSQL schema utilizing Sequelize ORM.

### Users
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string | not null, unique
email | string | not null, unique
hashedPassword | string | not null

### Artists
column name | data type | details
------------|------------|-------
id | integer | not null, pk
artistName | string | not null
genre | string |
about | string| not null


### Songs
column name | data type | details
------------|------------|-------
id | integer | not null, pk
songTitle | string | not null
length | decimal | not null
albumId | integer | fk Albums.id
artistId | integer | fk Artists.id

- ```albumId``` references ```Albums``` table
- ```artistId``` references ```Artists``` table
- Sequelize ```belongsTo``` ```Albums``` table

### Albums
column name | data type | details
------------|------------|-------
id | integer | not null, pk
albumTitle | string | not null
artistId | integer | fk Artists.id
releaseYear | integer | not null

- ```artistId``` references ```Artists``` table
- Sequelize ```belongsTo``` ```Artists``` table

