In order to set up a strike to be used with the `!Strike` command, some prep work is required.

This guide assumes you have already created your character sheet, have all your items or spells set up and have your sheet imported.

## Step 1 - Create the attack
On pf2.tools, there is a card called "Attacks". Let's start by clicking the `+` icon to create the attack.

![step 1](https://cdn.discordapp.com/attachments/667406203554365462/676444966662176808/unknown.png)

## Step 2 - Configuring the attack
This will add a small card with the default values for an unarmed strike. Next we must click the pencil icon that shows up when we hover over the icon to begin editing our command.

![step2.1](https://cdn.discordapp.com/attachments/667406203554365462/676445264021553152/unknown.png)

A window should open that displays the information for the attack. Our first step is to give our attack a name. This is the name you will have to type when you do the `!strike` command.

![step2.2](https://cdn.discordapp.com/attachments/667406203554365462/676445780810268717/unknown.png)

Next we must select what kind of attack this is. You can choose between a Melee, Ranged, Spell or Custom attack. 

![step2.3](https://cdn.discordapp.com/attachments/667406203554365462/676446205789732885/unknown.png)

If this strike is something other than an unarmed strike, you'll have to select an item or spell for the strike to be tied to. 

![step2.3.1](https://cdn.discordapp.com/attachments/667406203554365462/676446693151080448/unknown.png) or ![step2.3.2](https://cdn.discordapp.com/attachments/667406203554365462/676446815423299622/unknown.png)

## Step 3.1 - Configure your Spell Samage
If your strike is a spell you may notice there is no damage being displayed on the preview. This is because spells don't have a field for damage. Instead you have to type the damage roll on the "Damage" field. This value has to be a valid dice expression (See the `!Roll` command to see what a valid dice expression is).

![step3](https://cdn.discordapp.com/attachments/667406203554365462/676449106436292619/unknown.png)

## Step 3.2 - Configure Extra damage
If your strike is a Melee, Ranged or Custom strike and this strike deals extra damage (Such as a Barbarian's rage, Rogue's Sneak attack or Swashbuckler's Precise strike) you can add this extra damage on the "Extra Damage" field. 

Whatever you put in the Extra Damage field has to be a valid flat number or a Dice expression (See `!Roll` for more information). You then also should specify what kind of damage this extra damage is on the "Damage" field to the right.

![step3.2](https://cdn.discordapp.com/attachments/667406203554365462/676449986157740052/unknown.png)