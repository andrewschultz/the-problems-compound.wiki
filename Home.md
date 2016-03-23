This won't be a very big wiki, but it will explain what needs testing most.

This is also a big list, but if you are able to focus on one of these main points without even going through all the game, it is a big help.

## In-Game Stuff, arranged by approximate usefulness per testers' time spent
* Freak Control
 * is the scenery ok? Try to break interacting with it
 * are both ways to get the bad guy's attention adequately clued? Is at least one? (TALK TO HIM is no longer good enough)
* beyond Freak Control
 * the good ending (SKIP 9)
  * is the puzzle in the final room clearly clued? Did you find more than one way easily enough?
 * the very good ending (SKIP 10)
  * is the puzzle in the final room clearly clued? Did you find more than one way easily enough?
* the puzzle to get the very good ending
 * [[spoilers|Very Good Ending Spoilers]]
 * is it clear the chase paper is optional?
 * how annoying is the Insanity Terminal?
 * can you find the room with the New Puzzle?
 * is the New Puzzle okay, with or without the clue item (sorry being vague for spoilers) or simply trial and error?
  * can you test going the wrong way in the New Puzzle?
  * does the puzzle physically make sense? Is the (sub-enemy) suitably oppressive? Can I do better?
* Meal Square
 * off-cheese has been tested once, some bugs fixed
 * greater cheese has not been tested at all
 * cutter cookie was tested pre-release
 * look for if the room descriptions make sense
 * try to break the accelerated ending
* solve the jerks puzzle on your own several ways
 * observe them for hints to keep getting one right
 * don't solve the Insanity Terminal til the jerks are up, then examine it (I need a way to clue this)
 * try general abuse to break the puzzle
* solve the Insanity Terminal
 * standard way
 * keep guessing 1 right

##META-COMMANDS

* XP
 * is it clued well?
 * are the explanations basically right?
* player-advance commands (this looks like a lot, but you don't actually have to solve any puzzles--just spot stuff that might be obviously wrong)
 * remember to delete pcverbs(.glkdata) in order to clear what you "know"
 * what happens if you use a verb the game hasn't told you? Is it OK?
  * be sure that if you restart and try it again, the game doesn't give a warning
 * what happens if you use a verb the game has told you? Is it OK?
 * general stuff: is the text ok? Do the verbs themselves make sense?
 * spoilers
  * duck sitting
  * knock hard
  * figure a cut
  * notice advance
 * suitable reject for using them past Smart Street?
 * Are artifacts left over? Is the player's inventory ok/sensible?
  * "notice advance" probably needs the most checking. Someone random may be wandering around who shouldn't. This is the sort of thing I feel I *should* test but I never got around to it.
  * "figure a cut" needs the next most
  * "knock hard" should leave you empty handed
  * "duck sitting" should leave you with the gesture token
* ANNO (this may take a long time)
 * is it clued once the game ends?
 * how well does it work?
 * How are the side areas with the JUMP command?

## Random stuff I -could- test, but it'd be neat
* INVENTORY after picking up an item
* THINK/SCORE occasionally
* Try doing stuff in the middle of a conversation
* get sent to various "bad ends" (ATTACK other people and things, like Guy Sweet or the Game Shell. The Stool Toad is good to attack too)
* get more than 4 ticketies, or try to

## Release vs Beta Testing
* this should work, but if you can verify Beta bugs didn't slip into the release, it'd be a nice thing.
 * [The Release Version](https://github.com/andrewschultz/the-problems-compound/blob/master/The%20Problems%20Compound.gblorb) needs to avoid ACBYE, MONTY, JERK, JGO, BROBYE, CTC, SKIP
 * [The Beta Tester Version](https://github.com/andrewschultz/the-problems-compound/blob/master/beta-The%20Problems%20Compound.gblorb) should have them all, to help speed up testing