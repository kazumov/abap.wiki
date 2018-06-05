1. Go to [SAP licensing web site][c95a0578] 
2. Select `[x] NPL - SAP NetWeaver 7.x (Sybase ASE)` license type
3. In the server terminal window run the command: `saplicense -get`
4. The server will return the hardware key like `U1845222269`
3. Insert personal data and a hardware key
4. Check the "I Agree" checkbox
5. Push button "Generate"
6. Save the file in `...\Downloads\Distributives\`
7. Login to the SAP with credentials:

|Client|Login|Password
|:-:|:-:|:-:
|001|SAP*|Appl1ance

10. In the SAP Easy Access window run transaction `slicense`
11.  In the SAP License Administration transaction right click on an old (marked as a red circle) license end delete it
12. Push the button "install new license"
12. Select downloaded `NPL.txt` file, then "Open" button
13. Check the expiration date of the license and copy it to the calendar
14. Close the window
15. Log in as a `Developer`