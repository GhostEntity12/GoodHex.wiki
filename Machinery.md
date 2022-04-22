# Rats
Rats are the main 'unit' in the game and can be controlled by the [reticle](#Reticle). Rats are used for completing tasks. If no direction is given to a rat for a certain amount of time, the rat will begin roaming.

Rats all have randomly selected names.

## Stats
The rats will have stats which change some of their behaviours:

| Stat | Effect | 
|------|--------|
| Speed | Changes how fast the rat can move | 
| Strength | Changes how fast the rat does tasks/Speed when carrying an item | 
| Patience | Changes how far and how quickly the rat will start roaming.


## Special Rats
Special rats are unique hero rats which have special abilities that change how the game is played. Special Rats cannot have their stats increased.

| Special Rat | Effect |
|-------------|--------|
| Flying Rat  | Passes over obstacles |
| Necromancer Rat | Can revive a dead rat | 

# Reticle
Rats can be selected with a dynamic circle selection system. As the player moves the reticle around the screen with _Reticle Movement_, this will display a faint circle showing the selection space. Its size can be changed with the _Reticle Size Up_ and _Reticle Size Down_ buttons.

If a rat is in this circle while the _Select Rats_ button is pressed and released, it will become selected. Once it is selected, the player can move the cursor around and press the _Select Destination_ button to tell the mouse where to go. If a task is below the reticle when the _Select Destination_  button is pressed, it will assign the selected rats to the task instead.

# Tasks
Tasks are split into two categories, required tasks and optional tasks. Required tasks must be completed before the [timer](#Timer) runs out. Both tasks fill the task bar.

## Task Bar
The task bar is a measure of how much progress has been made in the level. To beat the level, the player must fill the task bar before the [timer](#Timer) runs out.

## Task Events
While tasks are being completed, there can/will be moments where progress of said task halts and requires player involvement through the completion of a minigame to continue the progress of the task.

For example, Rats will need to stir a cauldron (Required Task) but while the task is progressing the fire under the cauldron goes out. The player must select the cauldron task and rapidly press a button to reignite the fire (Task Event). Once the fire is reignited the task can continue progressing to its completion.

# Timer
Each level has a timer after which the level will end (represented by the end of the day). 

# End of day
At the end of each day, the player can select between receiving a number of rats (scaled to provide the 'minimum' number of rats required to complete the next level) and a [special rat](#Special Rats). 

The player also receives Cheese based on how well they did in the level.

## Cheese
Cheese is used to upgrade a rat's stats. The cost to upgrade a stat increases with how high the stat is.

# Random Events
Random events can occur throughout the level to halter player progression until the player removes them. This could be events such as a fire that needs to be put out, a stray cat appears that swipes at rats and needs to be shooed away.

# Hazards
Hazards are reoccurring threats that can kill rats. A hazard zone will be displayed for a number of seconds before the hazard takes effect. If a rat is in this area when it takes effect, the rat will die.

These might include a spitting fireplace or carnivorous plants.

# Controls
| Action | Button/Input |
|--------|--------------|
| Reticle Movement | LS |
| Reticle Size Up | RB |
| Reticle Size Down | LB |
| Select Rats | X |
| Select Destination | A |