# Installation Guide

1. Make sure you have Node.js server, MySQL server, and a HTTP server.
2. In the MySQL server create a data base called `ElementsGame` Ex: `CREATE DATABASE ElementsGame;`
3. In the new database create a table called `Elements` Use this command for correct fields: `CREATE TABLE Elements (ID int NOT NULL AUTO_INCREMENT, Name varcar NOT NULL, Color int(2) NOT NULL, TextColor int(2) NOT NULL, Unlocked int(1) NOT NULL DEFAULT 0, Votes int(2) NOT NULL DEFAULT 0, Timestamp timestamp NOT NULL DEFAULT CURRECT_TIMESTAMP, PRIMATY KEY(ID));`
4. In the new database a table called `Combinations` Use this command for correct fields: `CREATE TABLE Combinations (ID int NOT NULL AUTO_INCREMENT, ElementID1 int NOT NULL, ElementID2 int NOT NULL, ElementID3 int NOT NULL, PRIMARY KEY(ID));`
5. In the `Elements` table create some default elements **These elements should have `Unlocked = 1` and `Votes = 11`** *Color codes can be found in the note book referenced in README.md or in the Wiki page about colors*
6. Supply the correct `user`, `host`, and `password` in `nodeServer.js`
7. Change the port in `nodeServer.js` *If needed Default = 10000*
8. Update all instances of `URL` in `utils.js` to match the `nodeServer.js` IP and port
9. Run `nodeServer.js` with `Node.js` and `index.html` with an HTTP server
10. Connect to the IP/URL hosting `index.html`