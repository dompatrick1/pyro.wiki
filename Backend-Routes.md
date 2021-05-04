# API-Routes

## Albums
* An authorized user can get all or a single album
      
      * GET all albums       /api/albums
      * GET one album       /api/albums/:id

## Songs
      * GET all songs for album       /api/albums/:id/songs
      * GET one song from album       /api/albums/:id/songs/:id

## Plays
      * GET play count for an album       /api/albums/:id/plays/:id
      * POST initial play       /api/albums/:id/plays
      * PATCH increment play #       /api/albums/:id/plays/:id

## Following
      * GET all following       /api/users/:id/following
      * POST follow       /api/users/:id/following
      * DELETE follow       /api/albums/:id/following/:id

## Playlist
      * GET all playlists       /api/users/:id/playlists
      * GET one playlist       /api/users/:id/playlists/:id
      * POST playlists       /api/users/:id/playlists
      * DELETE playlist       /api/user/:id/playlists/:id

## Playlist Albums
      * GET all playlist albums       /api/user/:id/playlists/:id/playlistAlbums
      * POST playlist album       /api/user/:id/playlists/:id/playlistAlbums
      * DELETE playlist album       /api/user/:id/playlists/:id/playlistAlbums/:id



