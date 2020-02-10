These commands allow you to roll dice using your active character sheet or companion sheet. 

You can add `-c` at the *end* of any these commands will tell the bot to use your active character companion rather than your active character sheet.

Some commands allow you to add `-f` at the end *instead* of `-c` in order to perform that command as your active character's familiar.

Commands that allow you to put a `Bonus` accept any valid flat number or dice expression. For Example: `+5` or `+1d6` or `-10`

## !Roll
Aliases: !R

Usage: `!Roll <Dice Expression>`

This command will roll some basic dice. For more information as to what counts as a valid dice expression, you can refer to [this document](https://skizzerz.net/DiceRoller/Dice_Reference) to see what you can do with this command.

## !Check
Aliases: !C, !Skill, !SkillCheck, !SC

Usage: `!Check [Skill Name] <Bonus> <-c or -f>`

This command performs a skill check using your active character's bonuses to said check. Please note that **Perception** is considered a check as well. 

## !Save
Aliases: !Sv, !Throw, !SavingThrow

Usage `!Save [Saving Throw] <Bonus> <-c or -f>`

This command rolls a saving throw using your active character's bonuses to said saving throw.

## !Ability
Aliases: !A, !AbilityCheck

Usage: `!Ability [Ability Score] <Bonus>`

Perform an ability check.

## !Strike
Aliases: !S

Usage: `!Strike <Strike Name> <-c>`

List all of your strikes or perform a strike. To see how to create a strike in your pf2.tools sheet and ensure it works with Wayfinder, check out the [Creating Strikes](https://github.com/yoshisman8/Wayfinder/wiki/Creating-Strikes) guide.