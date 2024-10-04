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

# Commands

Below are DungeonAI’s commands. The bot relies on slash commands; this means, for example, that you can run help() by typing “/help”.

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
  **roll [dice] [goal] [private]:** Rolls a die.
  <br/>
  **link <url> [default] [allguilds]:** Link a character sheet to your user.
  <br/>
  **view [char]:** View the character sheets that you’ve linked.
  <br/>
  **unlink <char>:** Unlink characters from yourself.
  <br/>
  ”””
  <br/>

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

<!-- _roll:

roll
**** -->

### roll(dice='1d20', goal=None, private=False)

**/roll** - Default: rolls 1d20. Rolls a number of dice with minimum, maximum, and modifier.

* **Parameters:**
  * **parameter** – String representing the dice modifier to be rolled, in format skillname+statname+X or -X. (Default: 0).
    Calls your default character if non-numeric values are provided.
  * **goal** (*int*) – Value to meet or exceed when rolling. Reports back success/failure if given. (Optional)
  * **private** (*bool*) – Hide your roll and result from other users. (Default: False)
* **Returns:**
  Message indicating the rolled value and, if a goal was provided, whether it was a success or failure.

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
