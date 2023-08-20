PERMGROUP = citizen, ally, stranger, friend
PERMTYPE = build, use, attack (attack protected animals)

#####################################################################################

city

* new NAME 
* delete
* set NAME
* claim
* unclaim
* claimscolor COLOR
* invite PLAYERNAME
* uninvite PLAYERNAME
* kick PLAYERNAME
* join CITYNAME
* leave
* invitereceived  -  list of received invitations for city(to alliance)
* invitesent  - list of sent invitations (from this city to players)
* invite deny/accept  (CITYNAME) -  a/d invitation to join city
* inviteaccept ALLIANCENAME  -  accept invitation to alliance (for city)
* summonlist
* summon #
* summon set (in summon plot)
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
* plotsgroup
  * list   -  write down all city's plotsgroups
  * listplayers GROUPNAME  -  show members of group
  * create/delete GROUPNAME  - create/delete plotsgroup
  * add/kick GROUPNAME PLAYERNAME  - add/kick player to/from group
  * unadd GROUPNAME PLAYERNAME  -  remove invitation for player to group
  * plotadd/plotremove GROUPNAME  -  add/remove city's plot to/from group
  * set p GROUPNAME PERMGROUP PERMTYPE on/off  -  change permission for plotsgroup
* criminal
  * add/remove PLAYERNAME  - add player to list of criminals in the city.Criminal will be place in the prison, if killed by citizen with "city:militia" permission in the city's borders. [Now only mayor has this perm, i'll add rank for this.]
* prison
  * addcell (stand on the prison plot)  -  add new spawn point of the prison plot
  * removecell # (stand on the prison plot)  -  remove ^^
  * list (stay on the prison plot)  -  list all spawn points of the prison plot

RANKNAME is in bergperms and can be changed
by default it is assistant for city and alliance