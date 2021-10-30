### Duplicate Albums in an Artist's Discography
#### Preamble
Spotify has multiple versions of albums that I think are worth ignoring when creating a playlist of an artist's discography; I'm working on that functionality on branch `artists_disco` and [issue #18](https://github.com/okjuan/music-lib-bot/issues/18).

I guess this is a spotify-specific endeavor... who knows if other music streaming services do the same thing.

#### Notes
types of duplicates:
- identical name
- metadata in trailing parentheses or brackets
    - e.g. River: The Joni Letters (Expanded Edition)
    - e.g. V.S.O.P and V.S.O.P. (Live) are *not* duplicates
    - e.g. Collectors' Items [RVG Remaster]
    - e.g. Dig [Original Jazz Classics Remasters] v.s. Dig [Original Jazz Classics Remasters] (OJC Remaster)
- accents
    - Ascenseur pour l'echafaud
    - Ascenseur pour l'échafaud
- capitalization?
    - Ascenceur Pour L'Echafaud
    - Ascenseur pour l'echafaud
- tough ones...
    - e.g.
        - Miles Davis - In Person Friday And Saturday Nights At The Blackhawk, Complete
        - Miles Davis - In Person Friday Night At The Blackhawk, Complete
        - Miles Davis - In Person Saturday Night At The Blackhawk, Complete
    - e.g.
        - Yellow Submarine (Remastered)
        - Yellow Submarine Songtrack
- "and" vs "&"
    - Miles Davis & The Modern Jazz Giants v.s. Miles Davis And The Modern Jazz Giants
- metadata not in parentheses, brackets, or after dash
    - e.g. Sketches Of Spain v.s. Sketches Of Spain 50th Anniversary (Legacy Edition)

exceptions i.e. NOT duplicates:
- sometimes, only an alternative version of the album exists e.g. only an expanded edition
- Miles Ahead and Miles Ahead (Original Motion Picture Soundtrack)