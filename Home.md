# Installation Guide

1. Make sure you have Node.js server, MySQL server, and a HTTP server.
2. In the MySQL server create a data base called `ElementsGame` Ex: `CREATE DATABASE ElementsGame;`
3. In the new database create a table called `Elements` Use this command for correct fields: `CREATE TABLE Elements (ID int NOT NULL AUTO_INCREMENT, Name varcar(255) NOT NULL, Color int(2) NOT NULL, TextColor int(2) NOT NULL, Unlocked int(1) NOT NULL DEFAULT 0, Votes int(2) NOT NULL DEFAULT 0, Glow int(2) NOT NULL DEFAULT 0, Timestamp timestamp NOT NULL DEFAULT CURRECT_TIMESTAMP, PRIMATY KEY(ID));`
4. In the new database a table called `Combinations` Use this command for correct fields: `CREATE TABLE Combinations (ID int NOT NULL AUTO_INCREMENT, ElementID1 int NOT NULL, ElementID2 int NOT NULL, ElementID3 int NOT NULL, PRIMARY KEY(ID));`
5. In the `Elements` table create some default elements **These elements should have `Unlocked = 1` and `Votes = 11`** *Color codes can be found in the note book referenced in README.md or in the Wiki section about colors*
6. Supply the correct `user`, `host`, and `password` in `nodeServer.js`
7. Change the port in `nodeServer.js` *If needed Default = 10000*
8. Update all instances of `URL` in `utils.js` to match the `nodeServer.js` IP and port
9. Run `nodeServer.js` with `Node.js` and `index.html` with an HTTP server
10. Connect to the IP/URL hosting `index.html`

# Colors

Colors for elements are defined as a 2 digit decimal integer. The colors are as follows:

---

*   1 - Red | FF0000
*   2 - Orange | FF7F00
*   3 - Yellow | FFFF00
*   4 - Green | 00FF00
*   5 - Aqua | 00FFFF
*   6 - Blue | 007FFF
*   7 - Indigo | 0000FF
*   8 - Purple | 7F00FF
*   9 - Magenta | FF00FF
*   10 - Black | 000000
*   11 - White | FFFFFF
*   12 - Brown | 7F3F00
*   13 - Gray | 7F7F7F
*   14 - Dark Gray | 3F3F3F
*   15 - Transparent | 00000000
*   16 - Rainbow | Special