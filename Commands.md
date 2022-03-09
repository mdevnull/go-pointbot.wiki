# Public commands

`!points`

Show your current points

---

`!points gift <username> <points>`

Send some points to given username

---

`!bet <amount> [option]`

Place a bet. If broadcaster provided options you need to also add one option from the selection

---

`!stopwatch`

Starts and stops a user specific stopwatch

# Broadcaster Only Commands

`!so <username>`

Shoutout to username with a description of their last stream with category and title.

---

`!ppc <number>`

Set the points-per-chat value.

---

`!ffc <command> <1|0>`

Enabled or disables a command.
E.g. `!ffc points 0` would disable all the `!points` commands

## Betting

`!betting start <time> <method> [...options]`

Start a bet. Time in seconds that viewers can place bets. You need to provide a method that is either "pool" or "multi".
* pool - Split the points betting and lost among the winners according to points wagered.
* multi - Just 2x any winnings.

If no options are given viewers can bet on themself ( e.g. for stream games or whatever ) 

The bot will notify if the bet is closed but the broadcaster will have to end it with a result after that.

---

`!betting end <option>`

Ends the currently running bet. If you started the bet with options enter a valid option here as well.
If no option was provided enter the viewer username that won. 

**No check for correct spelling so watch out!**

---

`!betting cancel`

Cancel a running bet

---

## Points

`!points get <username>`

Show current point score of user.

---

`!points add <username> <points>`

Add given points to user.

---

`!points sub <username> <points>`

Removes points from user.

---

`!points del <username>`

Removes all points from user.