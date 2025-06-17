<!-- Dungeon AI documentation master file, created by
sphinx-quickstart on Mon Jun 17 21:53:44 2024.
You can adapt this file completely to your liking, but it should at least
contain the root `toctree` directive.

######################################
Welcome to Dungeon AI's documentation!
###################################### -->
<!-- .. autosummary::
   :toctree: _autosummary
   :template: custom-module-template.rst
   :recursive:

   commands -->
<!-- .. toctree::
   :maxdepth: 2
   :caption: Contents:

.. Indices and tables
.. ==================

.. * :ref:`genindex`
.. * :ref:`modindex`
.. * :ref:`search` -->

# General Commands

Below are DungeonAI’s general-use commands (for both players and GMs). The bot relies on slash commands; this means, for example, that you can run help() by typing “/help”.

<!-- _heal:

heal
**** -->

### heal(amount, overheal=False, selfheal=False, name='')

**/heal** - Applies healing.

* **Parameters:**
  * **amount** (*int*) – Amount of damage to heal. (Required)
  * **overheal** (*bool*) – Whether or not the healing should be able to give the target additional HP beyond their typical maximum. (Default: False)
  * **selfheal** (*bool*) – Whether or not to automatically apply healing to self. If false, it will generate a button that can be clicked by anyone instead. Default: False.
  * **name** (*str*) – The name of the entity or ability providing healing.
* **Returns:**
  A button (if selfhealing not requested) for healing and reports of all healing applied.

..image:: no_overheal.png

..image:: overheal.png

<!-- _help:

help
**** -->

### help()

**/help** - Lists available commands.

* **Returns:**
  “””
  <br/>
  **help:** Prints this help menu.
  <br/>
  **roll [dice] [goal] [autoexp] [private]:** Rolls a die.
  <br/>
  **link <url> [default] [allguilds]:** Link a character sheet to your user.
  <br/>
  **unlink <char>:** Unlink characters from yourself.
  <br/>
  **view [char]:** View the character sheets that you’ve linked.
  <br/>
  **heal <amount> [overheal] [selfheal] [name]:** Restore HP (button or self).
  <br/>
  **damage <amount> [bypass] [name]:** (GM) Create button for receiving damage.
  <br/>
  **mob_attack <name> [attack]:** (GM) Declare a mob attack.
  <br/>
  **mob_attack <name> [attack]:** (GM) Request a roll.
  <br/>
  **end_encounter [pips]:** (GM) Give out pips and prompt level up.
  <br/>
  **bestiary [mob] [private]:** (GM) View bestiary entries.
  <br/>
  ”””
  <br/>

..image:: help.png

<!-- _roll:

roll
**** -->

### roll(modifier='', goal=None, private=False)

**/roll** - Default: rolls 1d20 with no modifier. Rolls 1d20 with the provided modifier.

* **Parameters:**
  * **modifier** – String representing the dice modifier to be rolled, in format skillname+statname+X or -X. (Default: 0).
    Calls your default character if non-numeric values are provided.
  * **goal** (*int*) – Value to meet or exceed when rolling. Reports back success/failure if given. (Optional)
  * **autoexp** (*bool*) – Automatically gain exp for attempting the roll, if applicable. (Default: False)
  * **private** (*bool*) – Hide your roll and result from other users. (Default: False)
* **Returns:**
  Message indicating the rolled value and, if a goal was provided, whether it was a success or failure.

..image:: roll_auto.png

..image:: roll_manual.png

# Player Commands

Below are additional commands intended for player use.

<!-- _levelup:

levelup
******* -->

### levelup()

**/levelup** - Scans for current exp on your current default character sheet and rank/level up as appropriate.

* **Returns:**
  A levelup report with stat adjustment buttons, if applicable.

..image:: levelup.png

<!-- _link:

link
**** -->

### link(url, default=True, allguilds=False)

**/link** - Links a character sheet to your user on this server. If already linked, modifies link settings.

* **Parameters:**
  * **url** (*str*) – The URL or token of your character sheet. (Required)
  * **default** (*bool*) – Set the character sheet as your default character sheet for the current server. (Default: True)
  * **allguilds** (*bool*) – Make this character sheet accessible from all Discord servers you are in (Default: False)
* **Returns:**
  Message indicating the character ID, guild association status, and default status.

<!-- _unlink:

unlink
****** -->

### unlink(char)

**/unlink** - Unlink one or more characters from yourself.

* **Parameters:**
  **char** (*str*) – ‘all’, ‘guild’, a character ID, or a comma-separated list of IDs. (Required)
* **Returns:**
  Message indicating successfully removed data and data that was requested to be moved but was not present.

<!-- _view:

view
**** -->

### view(char='guild', private=True)

**/view** - View a list of your characters.

* **Parameters:**
  * **char** (*str*) – ‘all’, ‘guild’, ID,  or comma-separated list of IDs of characters you wish to view. (Default: guild)
  * **private** (*bool*) – Hide the message from other users in this server. (Default: True)
* **Returns:**
  A table of the requested character IDs and their associations.

..image:: view.png

# GM Commands

Below are additional commands intended for GM use.

<!-- _bestiary:

bestiary
******** -->

### bestiary(mob='', private=True)

**/bestiary** - View a bestiary page or table of contents.

* **Parameters:**
  * **mob** (*str*) – The creature you want to see the stats for. If unspecified, returns a list of available creatures. (Optional)
  * **private** (*bool*) – Whether or not the resulting message should be hidden from other users. (Default: True)
* **Returns:**
  Bestiary information.

<!-- _damage:

damage
****** -->

### damage(amount, bypass=False, name='')

**/damage** - Create a button for dealing damage.

* **Parameters:**
  * **amount** (*int*) – Amount of damage the button deals. (Required)
  * **bypass** (*bool*) – Whether or not the damage ignores DR. (Default: False)
  * **name** (*str*) – Name of the entity or ability dealing damage. (Optional)
* **Returns:**
  A button that, when clicked, assigns damage to the character of the player who clicked it.

..image:: damage_normal.png

..image:: damage_bypass.png

<!-- _end_encounter

end_encounter
************* -->

### end_encounter(pips=0)

**/end_encounter** - Ends the current encounter, giving players the opportunity to claim pips and level up.

* **Parameters:**
  **pips** (*int*) – How many pips to give out. (Default: 0)
* **Returns:**
  A button to claim pips and reminder to check for levelup.

..image:: pips.png

<!-- _mob_attack

mob_attack
********** -->

### mob_attack(mob,attack=""):

**/mob_attack** - Declares a mob attack, allowing players to respond.

* **Parameters:**
  * **mob** (*str*) – Name of the mob you want to attack with. (Required)
  * **attack** (*str*) – Number (1-3) or name of the attack you want to use. If blank, uses the first attack in the creature’s attack list. (Optional)
* **Returns:**
  Respond/Pass buttons for players and Roll button for GM.

..image:: mob_attack.png

<!-- _request

request
******* -->

### request(modifier, goal, message='', exp=True)

**/request** - Requests the specified roll from players.

* **Parameters:**
  * **modifier** (*str*) – A modifier, following the /roll syntax, for the roll. (Required)
  * **goal** (*int*) – The value to meet or exceed when rolling. This is not relayed in the resulting messsage. (Required)
  * **message** (*str*) – The message for the roll, to help players know what the roll is for. (Optional)
  * **exp** – Whether or not to automatically grant exp for attempting the roll, if applicable. (Default: True)
* **Returns:**
  A button that rolls as specified.

..image:: request_noskill.png
