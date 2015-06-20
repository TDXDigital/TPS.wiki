## API overview ##
####Library####
_** query only_

Access to the Library API is available at API/library/

querying API/library/ will list all entries limited to Refcode, artist, album, and status
* Refcode is the unique identifier for each entry in the database
* artist is the artist entry as entered into the database
* album is the album name as entered
* status is a integer value representing the situation of the entry based on the following values:
    * NULL = no data
    * 0 = rejected
    * 1 = accepted
    * 2 = review
    * 3 = damaged/destroyed/lost