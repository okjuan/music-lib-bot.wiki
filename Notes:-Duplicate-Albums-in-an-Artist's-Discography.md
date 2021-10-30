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

#### All Herbie Hancock Albums
'Round Midnight - Original Motion Picture Soundtrack
1+1

An Evening With Chick Corea & Herbie Hancock
An Evening With Herbie Hancock & Chick Corea In Concert (Live)
An Evening With...
CoreaHancock: An Evening With Chick Corea & Herbie Hancock (Live)

Blow-Up (Original Motion Picture Soundtrack)
Cantaloupe Island
Crossings
Death Wish: Original Soundtrack Album
Dedication
Directions in Music: Live At Massey Hall
Directstep

Dis Is Da Drum
Dis Is Da Drum

Empyrean Isles (Expanded Edition)
Fat Albert Rotunda

Feets Don't Fail Me Now
Feets Don't Fail Me Now
Feets Don't Fail Me Now (Bonus)
Feets Don't Fail Me Now (Expanded Edition)

Flood
Flood

Future Shock
Gershwin's World
HMV Jazz: The Herbie Hancock Collection
Head Hunters
Herbie Hancock Trio with Ron Carter & Tony Williams
Inventions And Dimensions (Expanded Edition)
Jammin' With Herbie
Jazz Africa (Live At The Wiltern Theatre/1986)
Les Incontournables du jazz : Herbie Hancock
Lite Me Up
Magic Windows
Maiden Voyage
Man-Child
Milestones of New Jazz Masters - Yeah!, Vol. 1

Monster
Monster
Monster (Bonus)
Monster (Expanded Edition)

Mr. Hands
Mwandishi
My Point Of View (Expanded Edition)
Perfect Machine (Expanded Edition)
Quartet
Riot - From Blue Note Sixties Sessions

River: The Joni Letters
River: The Joni Letters
River: The Joni Letters (Expanded Edition)

Secrets
Sextant
Sleeping Giant
Solos And Duets
Sound System
Speak Like A Child (Expanded Edition)
Sunlight
Takin' Off (Expanded Edition)
The Art of the Piano, Vol. 6
The Blue Note Albums
The Complete Blue Note Sixties Sessions

The Imagine Project
The Imagine Project
The Imagine Project

The New Standard
The New Standard
The New Standard

The Piano

The Prisoner
The Prisoner (Expanded Edition)

Then And Now: The Definitive Herbie Hancock
Third Plane
Thrust

V.S.O.P.
V.S.O.P. (Live)

Village Life

#### All Miles Davis Albums
"Four" & More
'58 Sessions: Featuring Stella

'Round About Midnight
'Round About Midnight (Mono Version)

1958 Miles
1960 (Live)

A Tribute To Jack Johnson
A Tribute To Jack Johnson

AURA
Agharta
All of You
Amandla

Ascenceur Pour L'Echafaud
Ascenseur pour l'echafaud
Ascenseur pour l'échafaud

At Last!
At Newport 1958
At Plugged Nickel, Chicago (Live)
Bags' Groove (Rudy Van Gelder Remaster)
Big Fun
Birdland 1951 (Reissue)
Birdsong
Birth Of The Cool

Bitches Brew
Bitches Brew (Legacy Edition)

Bitches Brew Live
Black Beauty: Miles Davis At Fillmore West
Blue Haze
Blue Moods
Caught Up In Circles (Live 1990)

Circle In The Round
Circle In The Round

Collector's Items
Collectors' Items
Collectors' Items (RVG Remaster)
Collectors' Items [RVG Remaster]

Dark Magus: Live At Carnegie Hall
Davis, Miles: Early Milestones (1945-1949)
Decoy

Dig [Original Jazz Classics Remasters]
Dig [Original Jazz Classics Remasters] (OJC Remaster)

Dingo - Selections From the Motion Picture Soundtrack
Directions
Doo-Bop
E.S.P.
Embraceable

Everything's Beautiful
Everything's Beautiful

Filles De Kilimanjaro

First Miles (Reissue - Bonus Tracks)
First Miles (Reissue)

Get Up With It
Greatest Miles Davis
Groovin' High
HMV Jazz - Soul Jazz - The Miles Davis Collection
Highlights from the Plugged Nickel
In A Silent Way
In Paris Festival International de Jazz May, 1949
Isle of Wight (Live)
Jazz At The Plaza
Jazz Showcase

Kind Of Blue
Kind Of Blue (Legacy Edition)

Les Incontournables du Jazz - Miles Davis
Live - Evil
Live Around The World
Live At The Fillmore East (March 7, 1970) - It's About That Time
Live in 1958 - 59
Merci Miles! Live at Vienne
Miles & Coltrane
Miles & Quincy Live at Montreux

Miles Ahead (Expanded Edition)
Miles Ahead (Mono Version)

Miles Ahead (Original Motion Picture Soundtrack)

Miles Davis (Vol. 1)
Miles Davis (Vol. 2)

Miles Davis - In Person Friday And Saturday Nights At The Blackhawk, Complete
Miles Davis - In Person Friday Night At The Blackhawk, Complete
Miles Davis - In Person Saturday Night At The Blackhawk, Complete


Miles Davis & The Modern Jazz Giants
Miles Davis And The Modern Jazz Giants

Miles Davis And Horns
Miles Davis At Carnegie Hall- The Complete Concert
Miles Davis At Fillmore: Live At The Fillmore East
Miles Davis In Concert: Live At Philharmonic Hall
Miles Davis Jazz Monument
Miles Davis Quintet: Freedom Jazz Dance: The Bootleg Series, Vol. 5
Miles Davis Quintet: Live In Europe 1967: The Bootleg Series, Vol. 1
Miles Davis at Newport: 1955-1975: The Bootleg Series, Vol. 4
Miles In Berlin
Miles In Europe
Miles In The Sky (Expanded Edition)
Miles In Tokyo
Miles Smiles
Miles at The Fillmore: Miles Davis 1970: The Bootleg Series, Vol. 3
Miles in Montreux (feat. Rich Margitza, Adam Holzman, Benny Rietveld) [Live]
Miles in the Sky
Miles: The New Miles Davis Quintet [Rudy Van Gelder Remaster]

Milestones
Milestones
Milestones (Mono)

Milestones of Jazz Legends - Jazz on Broadway, Vol. 1
Milestones of Legends Jazz Trumpets, Vol.5
Music From and Inspired by The Film Birth Of The Cool
My Funny Valentine
Nefertiti (Expanded Edition)

On The Corner
On The Corner

Original Jazz Movie Soundtracks, Vol. 1
Our Delight
Out Of Nowhere: The Rise Of Miles Davis
Pangaea
Panthalassa: The Music Of Miles Davis 1969-1974 Reconstruction & Mix Translation By Bill Laswell

Porgy And Bess
Porgy And Bess
Porgy And Bess
Porgy and Bess (Mono Version)

Quiet Nights
Rubberband

Seven Steps To Heaven
Seven Steps To Heaven (Expanded Edition)

Sketches Of Spain
Sketches Of Spain 50th Anniversary (Legacy Edition)
Sketches of Spain
Sketches of Spain (Mono Version)

Someday My Prince Will Come
Someday My Prince Will Come (Mono Version)

Sorcerer
Star People
Steamin' [Rudy Van Gelder edition]
Stockholm 1960 Complete
Take Off: The Complete Blue Note Albums
The Blue Note And Capitol Recordings
The Cellar Door Sessions 1970
The Classic Prestige Sessions, 1951-1956
The Complete Birth Of The Cool
The Complete Bitches Brew Sessions
The Complete Concert : 1964 (My Funny Valentine and "Four & More")

The Complete In A Silent Way Sessions
The Complete In A Silent Way Sessions

The Complete Jack Johnson Sessions
The Complete Live At The Plugged Nickel - 1965
The Complete On The Corner Sessions
The Complete in a Silent Way Sessions
The Final Tour: The Bootleg Series, Vol. 6
The Greatest Jazz Albums of 1956, Vol. 1
The Greatest Jazz Albums of 1957, Vol. 1
The Last Word - The Warner Bros. Years
The Lost Concert
The Lost Quintet

The Lost Septet
The Lost Septet (Live)

The Man With The Horn
The Man With The Horn

The Musings Of Miles
The Musings Of Miles

Timeless: Miles Davis
Trane's Blues

Tutu
Tutu (Deluxe)

Walkin'
Walkin'
Walkin'

Water Babies
We Want Miles
You're Under Arrest
オール・ザ・ベスト マイルス・デイヴィス

#### All Beatles Albums
1 (Remastered)
A Hard Day's Night (Remastered)

Abbey Road (Remastered)
Abbey Road (Super Deluxe Edition)

Beatles For Sale (Remastered)
Help! (Remastered)

Let It Be (Remastered)
Let It Be (Super Deluxe)
Let It Be... Naked (Remastered)

Live At The BBC (Remastered)
Live At The Hollywood Bowl
Magical Mystery Tour (Remastered)
On Air - Live At The BBC (Vol.2)
Please Please Me (Remastered)
Revolver (Remastered)
Rubber Soul (Remastered)

Sgt. Pepper's Lonely Hearts Club Band (Deluxe Edition)
Sgt. Pepper's Lonely Hearts Club Band (Deluxe Edition)
Sgt. Pepper's Lonely Hearts Club Band (Remastered)
Sgt. Pepper's Lonely Hearts Club Band (Super Deluxe Edition)

The Beatles
The Beatles (Remastered)

With The Beatles (Remastered)

Yellow Submarine (Remastered)
Yellow Submarine Songtrack