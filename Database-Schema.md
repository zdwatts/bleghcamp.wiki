## Database Schema

PostgreSQL schema utilizing Sequelize ORM.

### Users
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string | not null, unique
email | string | not null, unqique
hashedPassword | string | not null

### Artists
column name | data type | details
------------|------------|-------
id | integer | not null, pk
artistName | string | not null
albumId | integer | fk Albums.id

- ```albumId``` references ```Albums``` table
- Sequelize ```hasMany``` ```Albums``` table

### Songs
column name | data type | details
------------|------------|-------
id | integer | not null, pk
songTitle | string | not null
albumId | integer | fk Albums.id
artistId | integer | fk Artists.id

- ```albumId``` references ```Albums``` table
- ```artistId``` references ```Artists``` table
- Sequelize ``belongsTo``` ```Albums``` table
-

### Albums
column name | data type | details
------------|------------|-------
id | integer | not null, pk
albumTitle | string | not null
artistId | integer | fk Artists.id
songId | integer | fk Songs.id

- ```artistId``` references ```Artists``` table
- ```songId``` references ```Songs``` table
- Sequelize ```hasMany``` ```Songs``` table
- Sequelize ```belongsTo``` ```Artists``` table

