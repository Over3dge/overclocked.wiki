*Note to server hosts: Some of the commands in this list need extra configurations in order to work properly on your servers. You can learn about these configurations [here](https://github.com/Over3dge/overclocked/wiki/Server-Hosting-Guide#extra-configurations).*

OVERCLOCKED servers support a wide range of player commands if set up properly. Here's an extensive list of them:
### /alliance
This command can be used to create, join, or manage a player alliance.
- `/alliance create ALLIANCE_NAME` creates an alliance with the selected name for 1000 SPoints
  - replace `ALLIANCE_NAME` with the actual name of the alliance
- `/alliance public` makes your alliance public
- `/alliance private` makes your alliance private
  - all alliances are private by default
- `/alliance invite USE_COUNT` generates an invitation code that expires after it is used too many times
  - this only works for private alliances; public alliances can be joined by using the alliance's name instead of an invite code
  - regular members are unable to generate an invitation code for private alliances
  - replace `USE_COUNT` with the actual number of times you want the invite to be usable before expiry
- `/alliance join `INVITE_CODE` makes you join an alliance using their invitation code or name
  - replace `INVITE_CODE` with the actual invitation code of the alliance (or their name if they're a public alliance)
- `/alliance leave` makes you leave your alliance
- `/alliance destroy` fully deletes your alliance
- `/alliance plrlist` shows a list of players in your alliance with their alliance IDs and pb-ids
- `/alliance kick PLAYER_ID` kicks the selected player off of your alliance
  - replace `PLAYER_ID` with the player's alliance ID or pb-id
- `/alliance promote PLAYER_ID` promotes the selected player
  - replace `PLAYER_ID` with the player's alliance ID or pb-id
- `/alliance demote PLAYER_ID` demotes the selected player
  - you may demote yourself as a form of resignation
  - replace `PLAYER_ID` with the player's alliance ID or pb-id


### /code
This command can be used to redeem promo codes and purchases.
- `/code promo PROMO_CODE` redeems a promo code
  - replace `PROMO_CODE` with your actual promo code
- `/code purchase PURCHASE_CODE` redeems a purchase
  - replace `PURCHASE_CODE` with your actual purchase code

### /emote
This command can be used to emote.
- `/emote EMOTE_NAME` makes your character do the selected emote
  - replace `EMOTE_NAME` with the actual name of the emote

### /equip
This command can be used to equip certain items.
- `/equip CATEGORY ITEM` (un)equips the selected item from the selected category
  - replace `CATEGORY` and `ITEM` with the category and name of the actual item you want to (un)equip

### /help
This command can be used to display a help message showing a full list of commands.

### /lang
This command changes the language of the messages that pop on your screen.
- `/lang` displays supported languages and their code-names
- `/lang LANG_CODE_NAME` sets your language to the selected language
  - replace `LANG_CODE_NAME` with the actual code-name of the selected language

### /membership
This command can be used to check your VIP membership status.

### /powerup
This command can be used to give everyone a powerup.
- `/powerup INTERNAL_NAME` will apply the selected powerup to everyone currently in the game
  - this command will attempt to purchase the selected powerup using SPoints if it isn't found in your inventory
  - replace INTERNAL_NAME with the actual internal name of the desired powerup

### /shop
This command can be used to see items being sold on the server and purchase them using SPoints.
- `/shop` shows the categories of items you can buy from
- `/shop CATEGORY` shows the items that you can buy inside of the selected category
  - replace `CATEGORY` with the actual category you want to check out
- `/shop CATEGORY ITEM` buys the selected item from its category
  - replace `CATEGORY` and `ITEM` with the category and name of the actual item you want to buy

### /tag
This command can be used to control various tags that appear on you.
- `/tag rank` toggles your VIP (or staff) tag
- `/tag alliance` toggles your alliance tag
- `/tag league` toggles your league rank tag
- `/tag top` toggles your server tops rank tag
- `/tag custom CUSTOM_TEXT R_VALUE G_VALUE B_VALUE` creates a custom tag with custom text and color
  - replace `CUSTOM_TEXT` with your custom text
  - replace `R_VALUE`, `G_VALUE`, and `B_VALUE` with integers between 1 and 255 (1 and 255 included) in a way that resembles your desired color in RGB format
- `/tag custom delete` deletes your custom tag

### /wheel
This command can be used to configure and spin a wheel.
- `/wheel luck` increases the luck of your next spin in exchange for 5 SPoints
- `/wheel chaos` increases the chaos of your next spin in exchange for 5 SPoints
- `/wheel charge` gives your next spin an extra "charge" in exchange for 5 SPoints, meaning the wheel will spin an extra time without losing its luck nor its chaos
- `/wheel spin` spins the wheel