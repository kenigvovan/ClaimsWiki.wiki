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

### /plot
  * claim  -  command to buy plot with "for sale" state
  * unclaim  -  return back plot to the city (give up ownership of the plot)
  * fs #  -  set plot for sale (citizens can buy it) for # payment items. Also if it's a embassy plot then everybody can buy it.
  * nfs  -  remove "for sale" state
  * borders on/off  -  turn on/off highlight of plot borders<br>
  * plotmsgs on/off  - turn on/off msg of current plot<br>             
  * set
    * p PERMGROUP PERMTYPE on/off
    * name - change name of the plot, which will be written to player, when he go inside the borders
