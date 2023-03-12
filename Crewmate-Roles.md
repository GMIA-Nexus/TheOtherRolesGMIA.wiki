## Guesser
### **Team: Crewmates or Impostors**
The Guesser can be a Crewmate or an Impostor (depending on the settings).\
The Guesser can shoot players during the meeting, by guessing its role. If the guess is wrong, the Guesser dies instead.\
You can select how many players can be shot per game and if multiple players can be shot during a single meeting.\
The guesses Impostor and Crewmate are only right, if the player is part of the corresponding team and has no special role.\
You can only shoot during the voting time.\
Depending on the options, the Guesser can't guess the shielded player and depending on the Medic options the Medic/shielded player might be notified (no one will die, independently of what the Guesser guessed).\
\
**NOTE:**
- If a player gets shot, you'll get back your votes
- You can't guess the role **Nice Mini** for obvious reasons
- You can't guess the role **Lover**, you'll have to guess the primary role of one of the Lovers, to kill both of them
- Jester wins won't be triggered, if the Guesser shoots the Jester before the Jester gets voted out

### Game Options
| Name                                            | Description |
| ----------------------------------------------- | :---------: |
| Guesser Spawn Chance                            |      -      |
| Chance That The Guesser Is An Impostor          |      -      |
| Guesser Number Of Shots Per Game                |      -      |
| Guesser Can Shoot Multiple Times Per Meeting    |      -      |
| Guesses Visible In Ghost Chat                   |      -      |
| Guesses Ignore The Medic Shield                 |      -      |
| Evil Guesser Can Guess The Spy                  |      -      |
| Both Guesser Spawn Rate                         |      -      |
| Guesser Can't Guess Snitch When Tasks Completed |      -      |
-----------------------

## Mini
### **Team: Crewmates or Impostors**
The Mini can be a Crewmate (67% chance) or an Impostor (33% chance).\
The Mini's character is smaller and hence visible to everyone in the game.\
The Mini cannot be killed until it turns 18 years old, however it can be voted out.\
**Impostor Mini:**
  - While growing up the kill cooldown is doubled. When it's fully grown up its kill cooldown is 2/3 of the default one.
  - If it gets thrown out of the ship, everything is fine.

**Crewmate Mini:**
  - The Crewmate Mini aims to play out the strength its invincibility in the early game.
  - If it gets thrown out of the ship before it turns 18, everyone loses. So think twice before you vote out a Mini.

**NOTE:**
- If the Sheriff tries to kill the Mini before it's fully grown, they die, no matter if the Mini is a Crewmate or Impostor
- The Sheriff can kill the Impostor Mini, but only if it's fully grown up

### Game Options
| Name              |       Description        |
| ----------------- | :----------------------: |
| Mini Spawn Chance |            -             |
| Mini              | Mini Growing Up Duration |
-----------------------

## Seer
### **Team: Crewmates**
The Seer has two abilities (one can activate one of them or both in the options).
The Seer sees the souls of players that died a round earlier, the souls slowly fade away.
The Seer gets a blue flash on their screen, if a player dies somewhere on the map.

### Game Options
| Name                     |                              Description                               |
| ------------------------ | :--------------------------------------------------------------------: |
| Seer Spawn Chance        |                                   -                                    |
| Seer Mode                |   Options: Show death flash and souls, show death flash, show souls    |
| Seer Limit Soul Duration |          Toggle if souls should turn invisible after a while           |
| Seer Soul Duration       | Sets how long it will take the souls to turn invisible after a meeting |
-----------------------

## Engineer
### **Team: Crewmates**
The Engineer (if alive) can fix a certain amount of sabotages per game from anywhere on the map.\
The Engineer can use vents.\
If the Engineer is inside a vent, depending on the options the members of the team Jackal/Impostors will see a blue outline around all vents on the map (in order to warn them).
Because of the vents the Engineer might not be able to start some tasks using the "Use" button, you can double-click on the tasks instead.\
\
**NOTE:**
- The kill button of Impostors activates if they stand next to a vent where the Engineer is. They can also kill them there. No other action (e.g. Morphling sample, Shifter shift, ...) can affect players inside vents.

### Game Options
| Name                                      | Description |
| ----------------------------------------- | :---------: |
| Engineer Spawn Chance                     |      -      |
| Number Of Sabotage Fixes                  |      -      |
| Impostors See Vents Highlighted           |      -      |
| Jackal and Sidekick See Vents Highlighted |      -      |
-----------------------

## Sheriff
### **Team: Crewmates**
The Sheriff has the ability to kill Impostors.
If they try to kill a Crewmate, they die instead.

**NOTE:**
- If the Sheriff shoots the person the Medic shielded, the Sheriff and the shielded person **both remain unharmed**.
- If the Sheriff shoots a Mini Impostor, the Sheriff dies if the Mini is still growing up. If it's 18, the Mini Impostor dies.

### Game Options
| Name                        |                   Description                   |
| --------------------------- | :---------------------------------------------: |
| Sheriff Spawn Chance        |                        -                        |
| Sheriff Number of Shots     | The number of times the Sheriff is able to kill |
| Sheriff Cooldown            |                        -                        |
| Neutrals Can Die To Sheriff |                        -                        |
-----------------------

## Detective
### **Team: Crewmates**
The Detective can see footprints that other players leave behind.
The Detective's other feature shows when they report a corpse: they receive clues about the killer's identity. The type of information they get is based on the time it took them to find the corpse.
\
**NOTE:**
- When people change their colors (because of a morph or camouflage), all the footprints also change their colors (also the ones that were already on the ground). If the effects are over, all footprints switch back to the original color.
- The Detective does not see footprints of players that sit in vents
- More information about the [colors](#colors)
- During the meetings you can see, whether a player wears a darker or a lighter color, represented by (D) or (L) in the names.

### Game Options
| Name                                              |                                                      Description                                                      |
| ------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------: |
| Detective Spawn Chance                            |                                                           -                                                           |
| Anonymous Footprints                              | If set to true, all footprints will have the same color. Otherwise they will have the color of the respective player. |
| Footprint Interval                                |                                          The interval between two footprints                                          |
| Footprint Duration                                |                                     Sets how long the footprints remain visible.                                      |
| Time Where Detective Reports Will Have Name       |       The amount of time that the Detective will have to report the body since death to get the killer's name.        |
| Time Where Detective Reports Will Have Color Type |    The amount of time that the Detective will have to report the body since death to get the killer's color type.     |
-----------------------

## Sherlock
### **Team: Crewmates**
The Sherlock is a Crewmate that can investigate a specific kill during a limited amount of time.  
It needs to recharge by doing tasks.

## Lighter
### **Team: Crewmates**
The Lighter can turn on their Lighter every now and then, which increases their vision by a customizable amount.

### Game Options
| Name                              |                                  Description                                   |
| --------------------------------- | :----------------------------------------------------------------------------: |
| Lighter Spawn Chance              |                                       -                                        |
| Lighter Mode Vision On Lights On  |  The vision the Lighter has when the lights are on and the Lighter mode is on  |
| Lighter Mode Vision On Lights Off | The vision the Lighter has when the lights are down and the Lighter mode is on |
| Lighter Cooldown                  |                                       -                                        |
| Lighter Duration                  |                                       -                                        |
-----------------------

## Madmate
### **Team: Crewmate**
TheOtherRoles implementation by [tomarai](https://github.com/tomarai)

The Madmate is a crewmate that works to support the impostors.
The concepted originally comes from Are You a Werewolf?, and the name for this role is taken from [au.libhalt.net's mod](https://au.libhalt.net/#madmate) (Japanese only).

1. Functionally, the Madmate is a crewmate role.
2. If the Impostors win, the Madmate wins as well.
3. The Madmate doesn't know who the Impostors are, and vice versa.
4. The Madmate doesn't have tasks.
5. The Madmate cannot fix lights.

### Game Options
| Name                        |                      Description                       |
| --------------------------- | :----------------------------------------------------: |
| Madmate Spawn Chance        |                           -                            |
| Madmate Can Die To Sheriff  |         Allows the Sheriff to kill the Madmate         |
| Madmate Can Enter Vents     |         Allow the Madmate to enter/exit vents          |
| Madmate Has Impostor Vision | Give the Madmate the same vision as the Impostors have |
| Madmate Can Sabotage        |             Allow the Madmate to sabotage              |
| Madmate Can Fix Comm        |             Allow the Madmate to fix comms             |
-----------------------

## Medic
### **Team: Crewmates**
The Medic can shield (highlighted by an outline around the player) one player per game, which makes the player unkillable.\
The shielded player can still be voted out and might also be an Impostor.\
If set in the options, the shielded player and/or the Medic will get a red flash on their screen if someone (Impostor, Sheriff, ...) tried to murder them.
If the Medic dies, the shield disappears with them.\
The Sheriff will not die if they try to kill a shielded Crewmate and won't perform a kill if they try to kill a shielded Impostor.\
Depending on the options, guesses from the Guesser will be blocked by the shield and the shielded player/medic might be notified.\
The Medic's other feature shows when they report a corpse: they will see how long ago the player died.
\
**NOTE:**
- If the shielded player is a Lover and the other Lover dies, they nevertheless kill themselves.
- If the Shifter has a shield or their target has a Shield, the shielded player switches.
- Shields set after the next meeting, will be set before a possible shift is being performed.  

### Game Options
| Name                                         |                         Description                          |                                                    Options                                                    |
| -------------------------------------------- | :----------------------------------------------------------: | :-----------------------------------------------------------------------------------------------------------: |
| Medic Spawn Chance                           |                              -                               |                                                       -                                                       |
| Show Shielded Player                         |            Sets who sees if a player has a shield            |                                    "Everyone", "Shielded + Medic", "Medic"                                    |
| Shielded Player Sees Murder Attempt          | Whether a shielded player sees if someone tries to kill them |                                                  True/false                                                   |
| Shield Will Be Set After Next Meeting        |                              -                               |                                                  True/false                                                   |
| Medic Sees Murder Attempt On Shielded Player |                              -                               | If anyone tries to harm the shielded player (Impostor, Sheriff, Guesser, ...), the Medic will see a red flash |
-----------------------

## Mayor
### **Team: Crewmates**
The Mayor leads the Crewmates by having a vote that counts twice.\
The Mayor can always use their meeting, even if the maximum number of meetings was reached.

### Game Options
| Name               | Description |
| ------------------ | :---------: |
| Mayor Spawn Chance |      -      |
-----------------------

## Hacker
### **Team: Crewmates**
If the Hacker activates the "Hacker mode", the Hacker gets more information than others from the admin table and vitals for a set duration.\
Otherwise they see the same information as everyone else.
**Admin table:** The Hacker can see the colors (or color types) of the players on the table.\
**Vitals**: The Hacker can see how long dead players have been dead for.\
The Hacker can access his mobile gadgets (vitals & admin table), with a maximum of charges (uses) and a configurable amount of tasks needed to recharge.\
While accessing those mobile gadgets, the Hacker is not able to move.\
\
**NOTE:**
- If the Morphling morphs or the Camouflager camouflages, the colors on the admin table change accordingly
- More information about the [colors](#colors)
- During the meetings you can see, whether a player wears a darker or a lighter color, represented by (D) or (L) in the names.

### Game Options
| Name                                  |                                                   Description                                                   |
| ------------------------------------- | :-------------------------------------------------------------------------------------------------------------: |
| Hacker Spawn Chance                   |                                                        -                                                        |
| Hacker Cooldown                       |                                                        -                                                        |
| Hacker Duration                       |                                 Sets how long the "Hacker mode" remains active                                  |
| Hacker Only Sees Color Type           | Sets if the Hacker sees the player colors on the admin table or only white/gray (for Lighter and darker colors) |
| Max Mobile Gadget Charges             |                                                        -                                                        |
| Number Of Tasks Needed For Recharging |                                         Number of tasks to get a charge                                         |
| Can't Move During Cam Duration        |                                                        -                                                        |
-----------------------

## Shifter
### **Team: Crewmates or Neutral**
The Shifter can take over the role of another Crewmate, the other player will transform into a Crewmate.\
The Shift will always be performed at the end of the next meeting right before a player is exiled. The target needs to be chosen during the round.\
Even if the Shifter or the target dies before the meeting, the Shift will still be performed.\
Swapping roles with an Impostor or Neutral fails and the Shifter commits suicide after the next meeting (there won't be any body).\
The Shifter aims to save roles from leaving the game, by e.g. taking over a Sheriff or Medic that is known to the Impostors.\
This works especially well against the Eraser, but also gives the Eraser the possibility to act like a Shifter.\
The **special interactions** with the Shifter are noted in the chapters of the respective roles.\

A Neutral version of the Shifter, known as the Chain-Shifter, is able to steal roles from any player, regardless of their team. The shifted player then inherits the role of Chain-Shifter, and must steal another player's role. The player who retains the Chain-Shifter role at the end of the game automatically loses.

**NOTE:**
- The Shifter shift will always be triggered before the Erase (hence either the new role of the Shifter will be erased or the Shifter saves the role of their target, depending on whom the Eraser erased)
- If the Shifter takes over a role, their new cooldowns will start at the maximum cooldown of the ability
- One time use abilities (e.g. shielding a player or Engineer sabotage fix) can only used by one player in the game (i.e. the Shifter
can only use them, if the previous player did not use them before)

### Game Options
| Name                     |                    Description                     |
| ------------------------ | :------------------------------------------------: |
| Shifter Spawn Chance     |                         -                          |
| Shifter Shifts Modifiers | Sets if Lovers and/or Medic Shield will be shifted |
-----------------------

## Time Master
### **Team: Crewmates**
The Time Master has a time shield which they can activate. The time shield remains active for a configurable amount of time.\
If a player tries to kill the Time Master while the time shield is active, the kill won't happen and the
time will rewind for a set amount of time.\
The kill cooldown of the killer won't be reset, so the Time Master
has to make sure that the game won't result in the same situation.\
The Time Master won't be affected by the rewind.\
\
**NOTE:**
- Only the movement is affected by the rewind.
- A Vampire bite will trigger the rewind. If the Time Master misses shielding the bite, they can still shield the kill which happens a few seconds later.
- If the Time Master was bitten and has their shield active before when a meeting is called, they survive but the time won't be rewound.
- If the Time Master has a Medic shield, they won't rewind.
- The shield itself ends immediately when triggered. So the Time Master can be attacked again as soon as the rewind ends.

### Game Options
| Name                        |       Description       |
| --------------------------- | :---------------------: |
| Time Master Spawn Chance    |            -            |
| Time Master Cooldown        |            -            |
| Rewind Duration             | How much time to rewind |
| Time Master Shield Duration |
-----------------------

## Swapper
### **Team: Crewmates or Impostor**
During meetings the Swapper can exchange votes that two people get (i.e. all votes
that player A got will be given to player B and vice versa).\
Because of the Swapper's strength in meetings, they might not start emergency meetings
and can't fix lights and comms.

### Game Options
| Name                               |                      Description                       |
| ---------------------------------- | :----------------------------------------------------: |
| Swapper Spawn Chance               |                           -                            |
| Swapper can call emergency meeting | Option to disable the emergency button for the Swapper |
| Swapper can only swap others       |   Sets whether the Swapper can swap themself or not    |
-----------------------

## Tracker
### **Team: Crewmates**
The Tracker can select one player to track. Depending on the options the Tracker can track a different person after each meeting or the Tracker tracks the same person for the whole game.
An arrow points to the last tracked position of the player.
The arrow updates its position every few seconds (configurable).
Depending on the options, the Tracker has another ability: They can track all corpses on the map for a set amount of time. They will keep tracking corpses, even if they were cleaned or eaten by the Vulture.

### Game Options
| Name                               |                 Description                  |
| ---------------------------------- | :------------------------------------------: |
| Tracker Spawn Chance               |                      -                       |
| Tracker Update Interval            | Sets how often the position is being updated |
| Tracker Reset Target After Meeting |                      -                       |
| Tracker Can Track Corpses          |                      -                       |
| Corpses Tracking Cooldown          |                      -                       |
| Corpses Tracking Duration          |                      -                       |
-----------------------

## Snitch
### **Team: Crewmates**
When the Snitch finishes all the tasks, arrows will appear (only visible to the Snitch) that point to the Impostors (depending on the options also to members of team Jackal).
When the Snitch has one task left (configurable) the Snitch will be revealed to the Impostors (depending on the options also to members of team Jackal) with an arrow pointing to the Snitch.


### Game Options
| Name                                                    | Description |
| ------------------------------------------------------- | :---------: |
| Snitch Spawn Chance                                     |      -      |
| Task Count Where The Snitch Will Be Revealed            |      -      |
| Include Team Jackal                                     |      -      |
| Use Different Arrow Color For Team Jackal               |      -      |
| Snitch can't be guessed after finishing all their tasks |      -      |
-----------------------

## Bait
### **Team: Crewmates**

The Bait is a Crewmate that if killed, forces the killer to self report the body (you can configure a delay in the options).
Additionally, the Bait can see if someone is inside a vent (depending on the options the exact vent gets
an outline or all vents do).

### Game Options
| Name                         |                                                                             Description                                                                              |
| ---------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| Bait Spawn Chance            |                                                                                  -                                                                                   |
| Bait Highlight All Vents     | If set to true, all vents will be highlighted if a player is inside of one of them. If set to false, only the vents where players are siting in will be highlighted. |
| Bait Report Delay            |                                                                                  -                                                                                   |
| Warn The Killer With A Flash |                                                                                  -                                                                                     

## Medium
### **Team: Crewmates**

The medium is a crewmate who can ask the souls of dead players for information. Like the Seer, it sees the places where the players have died (after the next meeting) and can question them. It then gets random information about the soul or the killer in the chat. The souls only stay for one round, i.e. until the next meeting. Depending on the options, the souls can only be questioned once and then disappear.
During the meetings you can see, whether a player wears a darker or a lighter color, represented by (D) or (L) in the names.

Questions:
What is your Role?
What is your killer's color type?
When did you die?
What is your killers role? (mini excluded)

### Game Options
| Name                                         |                             Description                              |
| -------------------------------------------- | :------------------------------------------------------------------: |
| Medium Spawn Chance                          |                                  -                                   |
| Medium Cooldown                              |                                  -                                   |
| Medium Duration                              |                 The time it takes to question a soul                 |
| Medium Each Soul Can Only Be Questioned Once | If set to true, souls can only be questioned once and then disappear |
-----------------------

## Fortune Teller
### **Team: Crewmate**

Created by [haoming37](https://github.com/haoming37)

The Fortune Teller is a Crewmate with the power to divine a single player's role. They start out believing themselves to be an ordinary Crewmate, only awakening to their powers after completing a designated number of tasks.

## Watcher
### **Team: Crewmate or Impostors**
Created by [Virtual_Dusk](https://twitter.com/Virtual_Dusk)  

## Task Master  
### **Team: Crewmate**
Original Idea by [miru-y](https://github.com/miru-y)  
Task Master is a Crewmate that has special tasks.  
When all the tasks are completed, this player turns into a Task Master.  
When all the extra tasks are finished, the Crewmates will win.  
Note: The victory won't be triggered if the Task Master is dead.  