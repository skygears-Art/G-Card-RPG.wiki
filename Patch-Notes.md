         ~ Latest ~
Version 0.02b "Code Rework Update"
**  TLDR**
    - Refactoring All the Code to make easy to add and balance Cards, Items, Chubas and Enemies 
    - Change the infinite cards into there own mechanic called Items
    - Added New Cards and remove some
    - Almost all cards and Enemy Moves where changed to be more dynamic Effects
    - UI was changed to indicated more Information to accommodate for the more Dynamic Effects

**  New**
    - Added Item Slots to replaced the unlimited Cards
    - Item Slots now can hold Consumable, Artifacts and Innate Action (By default the innate Action is "Pass")
      - Innate Action are Special actions that Chuba can do after using it Artefact or Consumable
      - Consumable is an Item that have a limited amount of use per "run"
      - Artefact are special Items that can be used during the Run
      - Note the ability of change the Item SOON will come in a later update
    - Added Trigger Action as a new Type of Action that Activates when A condition Activates
    - Added Type and Subtypes for Cards, Items, Enemy Moves and Triggers
      - Harm Is a new Action Type that affects opposite force
      - Special Is a new Action Type That generally Affects the Arena or Chuba or Enemy Doing the Action
      - Aid Is a new Action Type that affects ally Forces
      - New Subtypes system is use to group similar cards on Subtypes like "Attack", "Buff", "Block", etc
    - Added new generic Cards and Item, also Rework the Effects and Indicators
      - New Generic "Charm" Stop Enemy from doing an Harm Action 
      - New Generic "Cleanse" clear a Chuba From All modifiers
      - New Generic "Disgust" Reduce the Defends of a random enemy by 50%
      - New Pippa Card "Trick Attack" Damage an Enemy and another random Enemy
      - New Tenma Card "Gorilla Pummel" Attack an enemy and silence it (Silence Enemy can't do Special Actions)
    - New Consumable "Broken Shield" Use it to reduce all damage by 80% for one turn

  **Changes**
    - Change How A turn is manage, Now during the Player turn The player can Choose the Active Chuba and Use One card or Item Per Chuba, After that the Chuba is "used" for that turn 
    - General Change To Status and Modifiers, Status are subdivided into less powerful but still limited Effects and there use on Enemy moves, Effects like Charm, Silence or Daze that limits the options but still allows other actions are more use on cards, Modifiers can affect more then Attack, but also defends and custom status
    - Chubas Now Have 3 define Stats that change Card Effects and the Chubas It self
      - Power, This stat dictates The damage the Chuba can do with Attack cards and such
      - Skill, This Stat is use by some cards when Helping Allies and do special Effects
      - Con, This Stat dictates How much HP the Chuba have and used by some Block cards
    - Enemy changes, now enemies spawn in a preset of formations, the scaling is more predictable, but still unbalance
    - Change to Spider Enemies
      - move pool no longer have a stun ins his kit
      - New move "Scary face" reduce the attack of a Chuba by 25%
      - New move "Ready" spider readies a Powerful move (Acid Spit)
      - New move "Acid Spit" reduce the defends of a Chuba by 66% for 2 turns
      - attack is now "Bite"
      - buff is now "Empower" next attack deals double damages (next attack is always bit)
    - Card changes
      - Blocks uses "con" to calculate armor
      - Inspire now adds 50% damage to attacks
      - Punch and ever other attack uses "Power" of the Chuba to calculate it attack
      - Gun Shot now deals less damage but buff Pippa in exchange
      - Distracting shot was taken and now Distract became a Pippas card still works the same
      - Trow bottle deal less damage and it target is random but adds "Rage" buff (Rage adds to the damage of attack equal to the rage counters rage buff state as long an attack card is use that turn)
      - Fluffy tails now also reduce damage by 33%
    - Now the Fight no longer start with a mighty shield but with two broken shield
    - UI Changes added a Turn indicator for the Player Turn and Enemy Turn
    - Took the card info from the message box now the description of the card will apear when your mouse hover over the card
    - The color of the Enemy move indicator show what Action Type is going to use (red for Harm, blue for Special and green for Aid)

**  Bug Fixes**
    This Update completely refactor the entire codebase, so there is not much point to show bug fixes please point out any bugs you found out in this update thanks

**  Next Update**
    - A Card build and Item selection system
    - Retouch to some mechanics
    - making a custom artwork for the enemy and background
    - Lia as a playable characters with 4 new cards
    - Add one more card for Tenma and Pippa
    - Add a party selection, so more Chubas can be Added    