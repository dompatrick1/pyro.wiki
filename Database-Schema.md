https://dbdiagram.io/d/6091711fb29a09603d135804


# Users
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| username        | varchar       | not null, unique       |
| email           | email         | not null, unique      |
| password        | varchar       | not null       |
| lastListen        | int       | not null       |
| image          | varchar       |        |

        * lastListen references Albums table

# Albums
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| title        | varchar       | not null, unique       |
| artist           | varchar         | not null      |
| year           | num         | not null      |
| image          | varchar         | not null      |

# Songs
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| songTitle              | varchar       | not null       |
| song        | varchar       | not null       |
| albumId         | integer         | not null      |

        * albumId references Album table

# Plays
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| play        | num       | not null       |
| userId        | integer       | not null       |
| albumId           | integer         | not null      |

        * albumId references Album table
        * userId references user table

# Following
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| userId        | integer       | not null       |
| followingId           | integer         | not null      |

        * userId references user table
        * followingId references user table

# Playlists
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name        | varchar       | not null       |
| userId          | integer         | not null      |

        * userId references user table

# Playlist Albums
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| albumId        | integer       | not null       |
| playlistId         | integer         | not null      |

        * albumId references Album table
        * playlistId references playlist table
