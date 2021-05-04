# Users
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| username        | varchar       | not null, unique       |
| email           | email         | not null, unique      |
| password        | varchar       | not null       |
| lastListen        | int       | not null       |
| image          | varchar       |        |

# Albums
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| title        | varchar       | not null, unique       |
| artist           | varchar         | not null      |
| year           | num         | not null      |
| plays           | num         |       |
| image          | varchar         | not null      |

# Songs
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| songTitle              | varchar       | not null       |
| song        | varchar       | not null       |
| albumId         | integer         | not null      |

# Following
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| userId        | integer       | not null       |
| followingId           | integer         | not null      |

# Playlists
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| name        | varchar       | not null       |
| userId          | integer         | not null      |

# Playlist Albums
| __Column Name__ | __Data Type__ | __Details__ |
|-----------------|---------------|-------------|
| id              | integer       | not null, primary key       |
| albumId        | integer       | not null       |
| playlistId         | integer         | not null      |
