# The RP Mastermind Wiki

Welcome **to the RP Mastermind Wiki! RP Mastermind is a multipurpose Discord bot for managing chat-based or gaming server roleplaying. RP Mastermind supports the following features:** 

* Character Profiles, default and custom
* Character statistics such as melee and spell attack power, mana, stamina and agility
* Monsters and encounters
* Melee attacks for characters
* Spells for characters
* Buffs for characters
* Armaments and armories, and equippable armaments with status modifiers.
* Items and inventory
* Trading items and currency between characters
* Vendors and buying and selling from them
* Guild bank
* Experience and Leveling
* Mass sparring between characters
* Dice rolls
* OOC bracketing
* Non-player character posting (NPCs)
* Character application and approval
* Custom server settings for leveling and restoration during encounters
* Four levels of access and control
* Random OOC fun commands
* Option for loading default items, spells, melee attacks, vendors and monsters

## General Information

RP Mastermind (RPMM) can be used to manage chat-based roleplay or Dungeons and Dragons-like campaigns on Discord. The command prefix is the equals sign (=). RPMM uses a direct message-based menu prompt system for most commands.

For example, using the ****=newchar**** command will initiate a DM with the user to prompt for the initial character fields. If the user has server DMs disabled, the bot will request the user reply in the same channel as the command. **=answer** will allow the user to reply to the bot.

Some commands will require arguments, such as an @ mention of a user or role, or the name of the item to be edited or deleted. Commands will always have a role required for their use, such as Administrator or Player. A few commands that only list characters or items can be run by any user on the server.

RPMM comes with no populated data, but can be loaded with default data if desired that is available to the bot.

### BOT ROLES

There are four roles required to use the bot.

* **Admin:**  The admin can run all commands of the bot, such as adding and deleting spells or items. The server owner must set the admin role. This is not the Discord server administrator role, and does not require additional permissions. It is only used to allow or deny users to run commands.
* ****Game Moderator:** **  The game moderator is able to start random encounters, add or delete monsters, give money, and give items.
* **NPC Manager:**  The NPC manager is able to create, edit and delete NPCs.
* **Player:**  A player is able to add, edit, and delete their character profile, and play as their character, and post as NPCs if allowed, and buy and sell items, and trade with other players. An admin role user must approve new characters.

For users that are both players and NPC Managers, for example, they will need to have multiple roles assigned.

## Basic Setup

The **=info** or **=help** command contains most of the information below.

The first command that must be run for the bot to operate is the **=setadminrole** command. The bot will not create the roles, but the bot can add and remove users from the roles. The **=setadminrole** command uses an @ role mention to set the administrator role. The Administrator role does not require Discord admin permissions, or any permissions at all. It is only used by the bot to determine who can run admin commands.

After the admin role is set, users in the administrator role may set the other three roles and add and remove users from those roles using the appropriate commands.

After the roles are set, an administrator can run the **=newsetup** command to set or change the default server settings fields. See the field reference page for what the server settings do. After this, all other data can be created, such as characters, items, spells, and so on.

## Creating and Approving Characters

A player may create a new character by using the **=newchar** command. After creation, an administrator may approve the character by using **=approvechar,** or deny the character by using **=denychar.** The administrator should provide a reason for the deny and allow the player to resubmit the application. If the application is so egregious it cannot be fixed, the administrator may delete the application entirely when denying the character.

Keep in mind that a character must have granted spells or melees, or have equipped an armament, in order to spar or participate in an encounter, or all they will be able to do is pass.

## NPCs and Alts

Since players may have multiple characters, Alts are provided as a way of posting as characters in play without having to change their Discord display name. An alt must specify what user or users are allowed to control it.

NPCs are non-player characters like guards, bartenders, and so on, and may be posted by anyone with the player role.

## Running an Encounter

A game moderator can begin a monster encounter by using the command **=newparty** followed by mentions (@) of the players in the encounter. Each player must then enter **=setencounterchar** to set a character for the encounter by using the DM system.

The game moderator then use the command **=encountermonster** and selects a server monster from the list by replying to the DM. This initiates the encounter. Each character will be told it is their turn and can use **=meleemonster** to select a melee attack to strike the monster or **=castmonster** to strike the monster with a spell. **=weaponmonster** will allow a character to strike the monster with an armament.

The game moderator may use **=monsterattack** on anyone's turn to randomly strike any party member with the monster's attack. The game moderator may also end the encounter early with the **=abortencounter** command, which resets all stats but does not restore items, and returns no experience or currency.

Players may also **=pass** on their turn but may not leave the encounter. The encounter ends when the monster's health reaches zero, and then everyone gets an even split of the currency drop and experience based on the damage they did to the monster.

The party will not disband automatically, in case there are multiple monsters to encounter. A party may disband with the **=disbandparty** command.

## Running a Mass Spar

Any player may initiate a spar with any number of players. The first command is **=newspargroup** followed by Discord mentions (@) of players wished to be in the spar group. 

Next, all mentioned players must reply **=sparconfirm** or **=spardeny** to join or not join the spar. If at least two people confirm the spar, then all players must select a character by entering **=setsparchar** and replying to the DM which character to use.

**=beginspar** will initiate the spar.

During combat, **=meleespar** will allow a character to select a melee attack and any target, and **=castspar** will allow a character to select a spell and any target. **=weaponspar** allows attack with an armament.

**=useitem** can be used out of turn to modify any statistic. Item usages have permanent effects on statistics.

A player may enter **=pass** if they have no mana or stamina, or do not wish to attack, and **=leavespar** will remove a character from the spar, gaining no experience but having no penalty on health.

## Buying and Selling

A character may buy an item they have currency for from any vendor using the **=buy** command. The money goes to the guild bank. Characters may sell items back to the bank as long as the bank has a sufficient balance to pay the player.

Characters may trade with each other using the **=trade** command. The bot does not enforce fairness, so it is up to the players to trust each other with a fair trade or to not backstab. Players can also use the **=sendcurrency** command to send each other money, even between their own characters, but again, the bot does not enforce fairness.

For armamemnts, a player may use the **=buyarsm**, **=sellarms**, and **=tradearms** commands, respectively.

## Creating and Using NPCs

Users must have the NPC role to create, post as, or edit and delete NPCs. The **=newnpc** command will create a new NPC, and users can post as characters using **=postnpc** or **=setnpc,** which sets an alias to all their posts. NPCs have a name, a shortcut, and a picture link for posting using webhooks as other characters.

## Leveling and Stats

Experience is gained during an encounter or spar. Winning a spar gains more experience than losing. Level differences also affect if experience is greater or lesser depending on who is higher level. The server settings control how much experience is required before leveling up. Experience is based on total damage during a spar or encounter.

Health, mana and stamina are directly tied to a character's level. The ratio is controlled by server settings.

Every time a character levels, they will earn stat points. Stat points can be applied to the non-level-tied statistics in any combination by the player. A GM can also grant stat points outside of encounters or spars for any reason, such as completing a quest outside the bot in regular play. GMs can also directly modify character statistics for any reason, such as completing a quest, changing races, and so on.

## Melees, Spells and Buffs

Melees are hand-to-hand or weapons-based physical combat. They will multiply the Attack field by their damage multiplier to calculate total damage and cost stamina.

Spells are magic-based attacks. They will multiply the MagicAttack field by their damage multiplier for total damage and cost mana.

Buffs are magic-based stat modifiers. They can raise or lower any statistic by a certain amount and cost mana, and can be used on self or any active character in a spar or encounter. Unlike items which have a permanent effect, buffs only last the duration of the event. For example, in an encounter, a character could use a buff to restore health to a party member, or during a spar, a character could use a buff to drastically lower an opponent's attack power.

## Auto-healing

The bot has the capability to auto-heal a character each turn during sparring or encounters. The three autoheal fields determine the ratio of recovery per health, mana, and stamina per turn. A fractional value, such as 0.1, will restore 10% of the statistic every turn. A value of zero will disable auto-heal for that statistic. Negative and greater than 1 values are allowed, but may result in a battle that cannot end by attacking.

## Items and Vendors

Items can be created with the =newitem command. Items may have effects on any stat and are permanent modifiers or boosters, as opposed to buffs which only last the duration of combat. Items are sold by vendors or may be granted by a GM for completing quests or defeating monsters.

## Armaments and Armories

Armaments are specialized, equippable items that are not consumed. A character may have as many armaments in their inventory as they want, but can only equip the head, left hand, right hand, chest, and feet slots, and only with armaments that fit those slots. Armaments may have multiple effects, but only hand-slot armaments can deal damage in combat. Any armament may provide defense or a status modification to Attack, MagicAttack, or agility. Negative effects are also possible, such as a heavy broadsword that deals massive damage but has a negative effect on agility, or enchanted armaments that do damage and also boost MagicAttack. A good example would be Mercury's boots from Roman mythology, as the armament provides both Defense and an Agility boost.

For damage, armaments do a random amount of damage between the maximum and the minimum specified in their data entry.

Armaments are sold by armories.

## Command Reference

### Setup commands

* ****=setadminrole** @Role:**  Owner Set the admin role. This must be done before any other setup. This can only be done by a server owner. See general for role descriptions.

* **=newsetup** Admin Set up the initial server parameters. See the fields below for descriptions.

* **=editsetup** Modify the existing server setup parameters.

* **=setplayerrole** @Role Admin Set the player role.

* **=setgmrole** @Role Admin Set the Game Moderator role.

* **=setnpcrole** @Role Admin Set the NPC manager role.

* **=listroles** None List the server roles.

* **=addadmin** @user1 @user2 Add users to the admin role. Only the server owner can do this.

* **=addnpcuser** @user1 @user2 Add users to the NPC role.

* **=addplayer** @user1 @user2 Add users to the player role.

* **=addgm** @user1 @user2 Add users to the GM role.

* **=deleteadmin** @user1 @user2 Delete users from the admin role. Only the server owner can do this.

* **=deletenpcuser** @user1 @user2 Delete users from the NPC role.

* **=deleteplayer** @user1 @user2 Delete users from the player role.

* **=deletegm** @user1 @user2 Delete users from the GM role.

* **=resetserver** Wipe all data from the bot for this server. Only the server owner may perform this action.

* **=invite** Get an invite link for the bot.

**=loaddefaults** Load some very basic default melees, items, and spells to the server.

### Character Commands

* **=newchar** Player Set up a new character. The bot will DM you for all new fields. An admin must approve a character to become active.

* **=editstats** Admin Modify character statistics. Specify the name of the character, the bot will DM you for new stats.

* **=editchar** <charname> Player Edit an existing character's profile. The bot will DM you for the fields.

* **=setcharbio** Player Set a character's biography (free text).

* **=setcharskills** Player Set the character's skills (free text).

* **=setcharstrengths** Player Set the character's strengths (free text).

* **=setcharweaknesses** Player Set the character's weaknesses (free text).

* **=setcharpowers** Player Set the character's powers and abilities (free text).

* **=setcharpersonality** Player Set the character's personality (free text).

* **=deletechar** <charname> Player Delete a character.

* **=getcharskills** None Get the current list of character spells and melee attacks.

* **=getcharprofile** None Get a character's complete profile.

* **=listmychars** Player List the current user's characters.

* **=listallchars** None List all server characters and their owners.

* **=listuserchars** @User None List a user's characters.

* **=addstatpoints** Player Spend earned stat points on character stats.

* **=givestatpoints** Game Moderator Grant stat points to a character.

* **=approvechar** Admin Approve a character for play.

* **=denychar** Admin Decline a character for play. A reason should be provided, and the admin has the option to delete the application entirely if it cannot be fixed.

* **=listunapprovedchars** None List the characters waiting to be approved or denied.

* **=getcharequipped name** See what the character currently has equipped in which slots.

* **=getchararms name** Get the armament inventory of a character.

### Alt commands

* **=newalt @user1 @user2** Create a new alt with the users mentioned allowed to control it.

* **=postalt shortcut post** Player Post as an alt if you are in the allowed user list.

* **=editalt altname** NPC Edit an alt.

* **=deletealt altname** NPC Delete an alt.

* **=lisalts** ** None List all server alts.

### NPC commands

* **=newnpc** NPC Create a new NPC.

* **=postnpc** Player Post as an NPC..

* **=editnpc** NPC Edit an NPC.

* **=deletenpc** NPC Delete an NPC.

* **=listnpcs:** ** None List all server NPCs.

### Monster commands

* **=newmonster** Game Moderator Add a new monster to the game.

* **=editmonster** monster name Game Moderator Edit an existing monster. The bot will DM you for the fields.

* **=deletemonster** monster name Game Moderator Delete a monster from the game.

* **=listmonsters** List all monsters on the server

* **=listmonster** monstername List a particular monster's data.

### Item Commands

* **=newitem** Admin Add a new item to the game.

* **=edititem** Edit an existing item. The bot will DM you for the fields.

* **=deleteitem** item name Remove an item from the game.

* **=listitems** List all equipment on the server.

* **=listitem** item name List a specific item's data.

### Melee Attack Commands

* **=newmelee** Admin Create a new melee attack.

* **=editmelee** Admin Edit an existing melee attack. The bot will DM you for the fields.

* **=deletemelee** attack name Admin Delete a melee attack.

* **=listmelees** None List all melee attacks on the server.

* **=listmelee** melee name List the data on a specific melee attack.

* **=givemelee** Admin Give a character a melee attack.

* **=takemelee** Admin Take a melee attack from a character.

### Spell Commands

* **=newspell** Admin Create a new spell.

* **=editspell** Admin Edit an existing spell.

* **=deletespell** spell name Delete a spell.

* **=listspells** Admin List all server spells.

* **=givespell** Admin Give a character a spell.

* **=takespell** Admin Take a spell away from a character.

* **=listspell** name List the data of a specific buff.

### Buff Commands

* **=newbuff** Admin Create a new buff.

* **=editbuff** Edit an existing buff.

* **=deletebuff** Delete a buff from the server.

* **=givebuff** Give a buff to a character.

* **=takebuff** Take a buff from a character.

* **=buff** Use a buff on a character during a spar or encounter.

* **=listbuffs** List all buffs on the server.

* **=listbuff** name Show the data for a specific buff.

### Vendor Commands

* **=newvendor** Create a new vendor with items.

* **=addvendoritem** Add items to an existing vendor.

* **=deletevendor** Remove a vendor from the game.

* **=deletevendoritem** Delete an item for a particular vendor.

* **=listvendors** List all vendors in the game.

* **=listvendor** <name> List all items of a particular vendor.

### Encounter Commands

* **=newparty** @user1 @user2 Game Moderator Set a new party with the specified users.

* **=disbandparty** Game Moderator Disband the current server party.

* **=setencounterchar** Player Set the player's character for the encounter.

* **=encountermonster** Game Moderator Begin the monster encounter.

* **=monsterattack** Game Moderator Have the monster attack a random party member.

* **=castmonster** Player Attack the monster with the specified spell.

* **=meleemonster** Player Attack the monster with the specified melee attack.

* **=weaponmonster** Attack the monster with an armament.

* **=abortencounter** Game Moderator End the encounter with no health penalty and no experience gained.

* **=pass** Pass on your turn.

### Sparring Commands

* **=newspargroup** @User1 @User2... Initiate a spar with two or more players.

* **=sparconfirm** Confirm you wish to spar if included in a spar group.**=spardeny** Decline the spar group invitation. If only player is left, the spar group disbands.

* **=setsparchar** Set the character to use for the spar.

* **=beginspar** Begin the spar. The bot will keep track of turns.

* **=meleespar** Target a user's character with a melee attack.

* **=castspar** Target a user's character with a spell.

* **=weaponspar** Target a user's character with an armament.

* **=leavespar** Leave a spar group. You gain no experience and your health returns to normal, but the other spar members do gain experience.

### Inventory Commands

* **=useitem** Use an item in the character's inventory on the character or another character.

* **=inventory** Character Name Get the inventory of a named character.

* **=myitems** Character name Show your character's items.

### Economy commands

* **=givecurrency** Game Moderator Give a character money!

* **=buy** Buy an item from a vendor.

* **=sell** Sell an item back to the game for money.

* **=trade** Give an item to another character. Be careful with trades, as there's no way to guarantee the other party will trade back!

* **=buyarms** Buy an armament from an armory.

* **=sellarms** Sell an item back to the game for money.

* **=tradearms** Give an armament to another character. Be careful with trades, as there's no way to guarantee the other party will trade back!

* **=sendcurrency** Send currency to another character, including your own.

* **=setbankbalance** Admin Update the bank guild balance.

### Fun and Utility Commands

* **=lurk** None Post a random lurk command.

* **=ooc** Post as the bot with OOC brackets.

* **=randomooc** @user Do something random to another user.

* **=roll** x**d**y None Roll x number of y-sided dice.

* **=pause** Post a --scene paused-- as narrator.

* **=unpause** Post --scene resumed-- as narrator.

* **=postnarr post** Post the post message as narrator.

* **=newscene** Post --new scene-- as narrator.

* **=endscene** Post --end scene-- as narrator.

### Armament Commands

* **=newarmament** Create a new armament.

* **=editarmament** Edit an existing armament.

* **=deletearmament** Delete an armament from the game.

* **=givearmament** Give an armament to a character.

* **=takearmament** Take an armament from a character.

* **=equiparmament** Equip a character with an armament from their inventory in an available, matching slot.

* **=unequiparmament** Remove an armamemnt from an equipped slot on a character.

### Armory Commands

* **=newarmory** Create a new armory.

* **=editarmory** Edit an existing armory.

* **=deletearmory** Delete an armory from the game.

* **=addarmoryitem** Add items to an armory.

* **=deletearmoryitem** Delete an item from the armory.

## Field Reference

### Server Settings Fields

* **GuildBankBalance:**  The total currency in the guild bank. Used for determining how much can be sold back to the guild or how much currency can be given by GMs.

* **StartingHealth:**  The amount of health new characters start with.

* **StartingMana:**  The amount of stamina new characters start with.

* **StartingAttack:**  The amount of attack power new characters start with for melee.

* **StartingDefense:**  The amount of defense against total damage a character starts with.

* **StartingMagicAttack:**  The amount of spell power a new character starts with.

* **StartingAgility:**  The amount of agility a new character starts with.

* **StartingIntellect:**  The amount of intellect a new character starts with (unused).

* **StartingCharisma:**  The amount of charisma a new character starts with (unused).

* **HealthLevelRatio:**  How many times the level a character's health is set to.

* **ManaLevelRatio:**  How many times the level a character's mana is set to.

* **StaminaLevelRatio:**  How many times the level a character's stamina is set to.

* **XPLevelRatio:**  How many times a level XP must total to before a new level is granted.

* **HealthAutoHeal:**  How much health is restored per turn during spars and encounters for characters as a multiplier of health. Set to zero for no restores, or less than 1 for partial autoheal (such as 0.1 for 10% per turn).

* **ManaAutoHeal:**  How much mana restores per turn.

* **StaminaAutoHeal:**  How much stamina restores per turn.

### Character Profile Fields

* **CharacterName:**  The given full name of the character.

* **Age:**  The age of the character.

* **Race:**  The race of the character (human, vampire, etc)

* **Gender:**  The gender, if known of the character (male, female, t
* rans, etc).

* **Height:**  The usual height of the character, if known (5'5'', 10 cubits, etc).

* **Weight:**  The mass on the current world of the character (180 lbs, five tons, etc).

* **PlayedBy:**  The name of the artist, human representation, actor, etc who is used to show what the character looks like (Angelina Jolie, Brad Pitt, etc).

* **Origin:**  The hometown or homeworld of the character (Texas, Earth, Antares, etc).

* **Occupation:**  What the character does for a living, if applicable (blacksmith, mercenary, prince, etc).

* **PictureLink:**  A direct upload or http link to a publicly accessible picture on the Internet. Google referral links don't always work.

### Character Statistic Fields

* **Attack:**  The base number for melee combat damage. Multiplied by the melee damage multiplier.

* **Defense:**  The total defense against all damage the character has. Subtracted from damage.

* **MagicAttack:**  The base number for spell damage. Multiplied by the spell damage multiplier.

* **Health:**  The amount of health a character has. When this reaches zero during sparring or monster enc
* ounters, the player is out of the group. Can be restored by buffs or items. Base is 20 times the level, and restores by 10% each turn.

* **Level:**  The character's current level, which determines health, mana and stamina. Also determines the experience gained by combat with characters or monsters of different levels.

* **Experience:**  The amount of experience a character has. To level up, a character must earn 20 times their current level in experience points.

* **Stamina:**  The amount of stamina a character has for melee combat. When this reaches zero, a chracter must pass or use a spell or item. Heals by 20% every turn.

* **Mana:**  The amount of mana for spells. When this reaches zero, a character must pass, use melee attacks or an item. Heals for 20% every turn.

* **Agility:**  How likely a character is to dodge an attack. Higher agility means greater speed.

* **Intellect:**  Currently unused.

* **Charisma:**  Currently unused.

* **Currency:**  How much money a character has for purchasing items.

### Character Additional Information Fields

* **Personality:**  Free text description of the character's personality (aloof, angry, intelligent)

* **Biography:**  Any information about the character's history (tragic past, family story, etc).

* **Description:**  Free text physical description of the character, especially if no play by or picture link is provided, or a description of alternate forms (such as wolf form, final form, etc).

* **Strengths:**  Free text description of what the character is good at (drawing, melee combat, science, magic.

* **Weaknesses:**  Free text description of what weaknesses the character has (silver, light, Kryptonite, etc).

* **Powers:**  The supernatural abilities the character has (such as magic, fire, telepathy.

* **Skills:**  Any speciality skills the character has (ace sniper, expert in arcane arts, engineer PhD, etc).

### Monster Fields

* **MonsterName:**  The name of the monster as appearing in encounters.

* **Description:**  A brief description of the monster physically, its temperament, and powers.

* **Health:**  The total health of the monster. When this reaches zero, the encounter ends. It does not restore.

* **Level:**  The level of the monster, used for calculating experience.

* **Attack:**  The attack power of the monster. The monster's damage multiplier will be a random number between one and five.

* **Defense:**  The defense against player damage the monster has.

* **Element:**  The magic element of the monster, currently unused.

* **MagicAttack:**  The spell power of the monster, currently unused.

* **MaxCurrencyDrop:**  The maximum amount of money the monster drops when the encounter ends. The drop will vary between 1 and this maximum and is evenly split among the server party.

* **PictureLink:**  A picture of the monster, either Internet link or direct Discord upload.

### Item Fields

* **EquipmentName:**  The name of the item as it will appear in the inventory and vendor lists.

* **EquipmentDescription:**  A description of the item.

* **EquipmentCost:**  How much currency a player must have to purchase the item.

* **MinimumLevel:**  The minimum level a character must be to use an item. A player may purchase a higher-level item but will not be able to use it until their level is the minimum or higher.

* **StatMod:**  Which character statistic this item modifies (Health, Stamina, Mana, Attack, Defense, MagicAttack, Agility).

* **Modifier:**  The value this item modifies the statistic by. A positive value increases the stat, a negative one decreases it. So a healing potion could be 100, and a cursed item -500.

* **Picture Link:** A picture of the item.

### Melee Attack Fields

* **AttackName:**  The name of the melee attack as it appears in combat (punch, kick, body slam).

* **StaminaCost:**  How much stamina will be used to perform the attack.

* **MinimumLevel:**  The minimum level required for this attack. A character may know a technique at a lower level but cannot use it in combat.

* **DamageMultiplier:**  How much to multiply the character's base attack power by for total damage.

* **Description:**  A description of the attack (free text).

* **Picture Link:** A picture of the attack.

### Spell Fields

* **SpellName:**  The name of the spell as it appears in combat or skill lists.

* **Element:**  The magic element of this spell (currently unused).

* **ManaCost:**  The amount of mana drained to perform the spell.

* **MinimumLevel:**  The mininum level required to use the spell. A character may know higher-level spells but cannot use them in combat.

* **DamageMultiplier:**  The value by which MagicAttack is multiplied for total spell damage.

* **Description:**  A free text description of the spell, such as what it looks like or its effects.

* **Picture Link:** A picture of the spell.

### Buff Fields

* **BuffName:**  The name of the buff spell.

* **ManaCost:**  The amount of mana drained to use the buff.

* **MinimumLevel:**  The minimum level required to use the buff.

* **StatMod:**  The status modified by the buff.

* **Modifier:**  The amount, positive or negative, of the buff's modification to the status.

* **Description:**  A free text description of the buff.

### Vendor Fields

* **VendorName:**  The name of the vendor as it appears in buying items.

* **ItemList:**  A comma delimited list of item IDs available for purchase.

### Armament Fields

* ArmamentName: The display name of the armament.

* Description: The free text description of the armament.

* ArmamentCost: How much currency the armament will sell for.

* MinimumLevel: The minimum level required to use the armament.

* StatMod: The status field modified by the armament (Attack, MagicAttack or Agility)

* Modifier: The amount a statistic is modified by the armament.

* Slot: The slot the armament can be equipped in (Head, Hand, Chest, or Feet)

* MinimumDamage: The minimum damage the armament can do (zero for status only items).

* MaximumDamage: The maximum amount of damage the armament can do (zero for status only items).

* Defense: The amount of defense added by the armament (zero for non-defensive armaments).

* Picture Link: A picture of the armament.

### Armory Fields

* **ArmoryName:** The display name of the armory.

* **ArmamentList:** The list of armaments for sale at this armory.