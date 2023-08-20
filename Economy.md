To be able to create city/village etc. you would need some currency, by default a payment item is rust gear, 
can be changed using config file "NAME_OF_PAYMENT_ITEM" from "gear-rusty" to something else ("domaing:item_code_path").
> Don't forget to change "MAX_AMOUNT_COINS_IN_STACK" as well to maximum stacksize of the payment item.

Mod (at least for now) do not provide virtual money accounts, all your, let say coins, you'll need to have in your inventory
or in your chest bank.
To set up your chest bank you will need normal chest, sign and something to write on it.
There 3 types of banks:
* player's
* city
* alliance <br>

To create one of them you write type name in [TYPE] and name of player/city or alliance after that as it is shown on screenshot.
<details> 
<summary>Chest banks</summary>
<img src="https://github.com/kenigvovan/ClaimsWiki/assets/37613808/5aab3573-e2f8-48bd-af81-d1ebe54063a2.png"  width="600" height="300">
</details>
If bank was created you'll get message in the chat.
There are some restrictions:

* player can create only their own player's chest bank
* city bank only in city plots <br>

If chest was broken then bank is also removed.

By default every real day money is collected from citizens and stored in city bank.
Also money is collected from city itself: basic cost of the city - "CITY_BASE_CARE" in config + 
for every claimed plot. Cost of plot types can be also changed in config.

If player didn't have enough money to pay then it can be kicked if "DELETE_CITIZEN_FROM_CITY_IF_DOESN_PAY_FEE" is true in config.
City has "CITY_MAX_DEBT" and after it is reached city will be removed.


