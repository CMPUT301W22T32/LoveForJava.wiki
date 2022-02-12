Object-Oriented Analysis-CRC cards

1. Class: Player 
Collaborators: QR code
Responsibility: See own profile, automatically log into own account as the device can identify the player, Add new QR codes, See list of QR codes added to account, remove QR codes, see highest and lowest scoring QR codes, see sum of scores of QR codes scanned, see total number of QR codes scanned, see other player’s profiles

2. Class: Owner
Collaborators: Player
Responsibility: Store small images online? , delete QR codes that are bad or malicious, delete players

3. Class: Search
Collaborators: Player, Location
Responsibilities: search for other players by username, search for nearby QR codes

4. Class: Location
Collaborators: Search, Map
Responsibilities: see a map of nearby QR codes

5. Class: Scoring 
Collaborators: QR code, Player, Game
Responsibilities: do all the necessary calculations

6. Class: QR code 
Collaborators: Player, Owner, Search, Location, Scoring 
Responsibilities: keep track of who has seen it, hash and store without retaining private info

7. Class: Database
Collaborators : Player, Owner, Search, Location
Responsibilities: store key-value pairs of location and score, store players with unique user id, store owners with list of owned players, be searchable

8. Class: Camera
Collaborators : QR code
Responsibilities : Scan QR codes

9. Class: Game
Collaborators : Scoring
Responsibilities : see game-wide high scores of all players, see an estimate of my ranking for the highest scoring unique QR code, see an estimate of my ranking for the total number of QR codes scanned, see an estimate of my ranking for a total sum of scores of QR codes scanned

10. Class: QR code page
Collaborators : QR code, Location, Player
Responsibilities: Flag malicious code, comment on code, gallery view of images, 

11. Class: Map
Collaborators : Location
Responsibilities: visualize the list of locations
