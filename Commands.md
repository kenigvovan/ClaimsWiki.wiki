### PERMGROUP = friend, citizen, stranger
### PERMTYPE = build, use, attack (attack entities)

***


###  /city

* new NAME 
* delete
* set NAME
* claim
* unclaim
* claimscolor COLOR
* invite/uninvite/kick PLAYERNAME
* join CITYNAME
* leave
* invitesent  - list of sent invitations (from this city to players)
* invite deny/accept  (CITYNAME) -  a/d invitation to join city
* set
  * p PERMGROUP PERMTYPE on/off
  * invmsg MSG
  * fee #
  * open on/off
  * pvp/fire/blast on/off
* rank
  * add/remove RANKNAME PLAYERNAME
  * list
  * list PLAYERNAME

### /citizen
  * friend add/remove PLAYERNAME
  * info PLAYERNAME
  * invitelist show #
  * set
     * p PERMGROUP PERMTYPE on/off
