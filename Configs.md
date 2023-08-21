There are 3 files in which you can change setting - claims.json, alliance_level_info.json and city_level_info.json

city_level_info.json:

* amountOfPlots   -  amount of plots city can claim on specific level
* outGo  -  amount of payment items city will pay (without price of plots)
* summonPlots  -  amount of summon plots city can have

claims.json:

* NAME_OF_PAYMENT_ITEM - code of item, which is used as payment
* CITY_ACCOUNT_STRING_PREFIX - Added to the name of city's money account
* ALLIANCE_ACCOUNT_STRING_PREFIX - Added to the name of alliance's money account
* CACHE_CHEST_BANK_CHUNKS_USED - Amount of money in the chest are saved to cache, let game not to load chunks only to check bank status or withdraw payment
* NEW_CITY_COST- Price of a new city
* NEW_ALLIANCE_COST - Price of a new alliance
* NEW_VILLAGE_COST - Price of a new village
* CITY_NAME_CHANGE_COST - City rename cost
* DELETE_CITIZEN_FROM_CITY_IF_DOESN_PAY_FEE - If true, citizen will be kicked from city if didn't pay fee
* CITY_BASE_CARE - Amount of money city will pay everyday in addition to other expenses
* ALLIANCE_BASE_CARE - Same ^ , but for alliance
* CITY_MAX_DEBT - After this threahold city will be deleted, if == 0, then there is not limit and city just won't be able to claim new plots, rename atc.
* CITY_ALLIANCE_DEBT - Same ^ logic
* NEUTRAL_ALLANCE_PAYMENT - If alliance uses neutral state, it will pay this amount of coins every day
* ADDITIONAL_COST_OF_NO_PVP_PLOT - For every plot with no-pvp flag city will pay (if true)
* ALLIANCE_RENAME_COST - Alliance rename cost
* ALLIANCE_MAX_FEE - Max fee alliance can set for every city
* PLOT_CLAIM_PRICE - Price to claim new plot(by city)
* MAX_CITY_FEE - Max fee city can set for citizens
* SUMMON_PAYMENT - Price of teleporation on summon plot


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