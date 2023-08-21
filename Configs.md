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
* CLOSED_ECONOMY - All fee collected will be stored on global account
* GLOBAL_ACCOUNT_NAME - Name of global account

//DATABASE
* PATH_TO_DB_AND_JSON_FILES -
* DB_NAME -
* MANUALLY_BACKUP_FILE_NAME - 
* DAILY_BACKUP_FILE_NAME - 
* HOURLY_BACKUP_FILE_NAME -
* PERMS_FILE_NAME - 

//CHAT
* USE_MOD_CHAT_WINDOW - If true, all messages from mod will be sent to mod's chat tab
* CHAT_WINDOW_NAME - Name of mod's window. If you change it, previously created window will NOT be removed automaticly
* PREFIX_COLOR_PLAYER - 
* NAME_COLOR_PLAYER - 
* POSTFIX_COLOR_PLAYER -
* CITY_COLOR_NAME - 
* MAX_CITIZEN_TITLE_LENGTH - Max prefix length of title for city's citizen
* LOCAL_CHAT_DISTANCE - In this ditance local chat will send messages

//INVITATIONS
* MAX_SENT_INVITATIONS_CITY
* MAX_SENT_INVITATIONS_VILLAGE
* MAX_RECEIVED_INVITATIONS_CITY
* MAX_RECEIVED_INVITATIONS_PLAYER
* MAX_SENT_INVITATIONS_ALLIANCE





