//TODO
There are 3 files in which you can change setting - claims.json, alliance_level_info.json and city_level_info.json

city_level_info:

amountOfPlots   -  amount of plots city can claim on specific level
outGo  -  amount of payment items city will pay (without price of plots)
summonPlots  -  amount of summon plots city can have
claims.json:

There are a lot of different setting, part of them already have comment (other will be added).

Below is part of them:

PATH_TO_DB_AND_JSON_FILES  -  path to directory where json file (not claims.json, it will be in ModConfig) will be stored
DB_NAME, MANUALLY_BACKUP_FILE_NAME, DAILY_BACKUP_FILE_NAME, HOURLY_BACKUP_FILE_NAME  -  DB files names
NEW_CITY_COST, NEW_ALLIANCE_COST, NEW_VILLAGE_COST  and others  -  prices for creation
HOUR_NEW_DAY_START  -  real time hour when taxes collected
MIN_DISTANCE_FROM_OTHER_CITY_NEW_CITY  -  min distance between cities
BLOCKED_COMMANDS_PRISON  -  list of commands which players can not use in prison
PROTECTED_MOB_TYPES  -  names of mobs which will be protected in plot
AGREE_FOR_CONFLICT  -  both alliancies have to agree on the start of the conflict
MAX_LENGTH_CITY_NAME 
SUMMON_MIN_PLAYERS  -  count of players which should be near the summon plot to let player to tp (can be 0)
SUMMON_HOR_RANGE and SUMMON_VER_RANGE    -   used by summon plot
SUMMON_ALLOWED   -  
PLOT_BORDERS_COLOR_WILD_PLOT, PLOT_BORDERS_COLOR_ALLY_PLOT, PLOT_BORDERS_COLOR_ENEMY_PLOT  - rgb colors for different state of plot
MAX_NUMBER_INNER_CLAIM_PER_TAVERN  -  max count of inner claims for tavern plot
NEW_CITY_ONLY_BY_ITEM   -   new city can be  created only by item from claimsExt mod