# encounter

[![CI](https://github.com/undefined-art/encounter/actions/workflows/ci.yml/badge.svg)](https://github.com/undefined-art/encounter/actions/workflows/ci.yml)

Running a fight as a game master means juggling a lot at once: whose turn it is, who is at 3 hit points, who got knocked prone two rounds ago. encounter holds all of that for you, in your terminal, and makes it look like a 16-bit RPG while it's at it.

![The battle screen](docs/battle.svg)

Your hero (whoever is selected or acting) stands on the left, the monster on the right. Fall in battle and you get a tombstone. Underneath are the turn order and the log. Every change is saved straight away, so closing the terminal mid-fight costs you nothing.

## Getting it running

You need [Blood](https://blood-lang.org/) 0.0.28, on macOS (Apple Silicon) or Linux.

```sh
blood build --release -o encounter .
./encounter
```

Give it a window of at least 80×24 with 24-bit colour. Start it from the project folder, since that's where it looks for `monsters.json`. Want to keep a second fight around? Name the file: `./encounter cave.json`.

It starts in Russian. One press of `l` gets you English, and it remembers that.

## Your first fight

If you get lost, look under the picture. It says whose turn it is and what to press.

1. Press `a`, type `goblin 3`. Three goblins show up, hit points and initiative already rolled.
2. Press `a` again for your players: `Lyra 17 24 15` means name, initiative, hit points, armor class.
3. `n` starts round one. Press it again each time a turn is over.
4. Choose a target with the arrow keys. If a monster is up, `f` makes it attack. If it's a hero's turn, your player rolls at the table and you type the damage after `d`, either as `7` or as `2d6+3`.

Typed 17 instead of 7? `u` takes it back. When the last enemy drops, hit `e` twice and the monsters are cleared away. Your heroes stay, and so does the experience.

## Keys

The bottom line only shows what's useful right now. `?` shows everything. A Russian keyboard layout works too, so there's no need to switch.

| Key | What it does |
|---|---|
| `n` | next turn |
| `f` | the monster whose turn it is attacks your target |
| `s` | death saving throw |
| `d`, `h` | damage, heal |
| `a`, `x` | add someone, remove them (`x` twice) |
| `c` | conditions |
| `i`, `o` | fix initiative, jot a note |
| `r` | roll some dice |
| `u` | undo, up to 50 steps back |
| `e` | end the fight (twice) |
| `j` | full log, arrows to scroll, Esc to leave |
| `b`, `l` | change the place, change the language |
| `q` | quit |

![Conditions](docs/conditions.svg)

## The log

The last few events sit next to the turn order. When someone asks "wait, who hit me?", press `j` and scroll back through up to 200 of them. It isn't saved, though: quit and it's gone.

![Log](docs/journal.svg)

## What it handles for you

**Turns.** Dead monsters get skipped. A hero who is down still gets a turn, because they have a death save to make.

**Attacks.** d20 plus the monster's bonus, against the target's armor class. Natural 20 doubles the dice, natural 1 always misses.

**Death saves.** 10 or higher is a success. A 1 counts as two failures, a 20 puts the hero back up with 1 hit point. Three successes and they're stable, three failures and they're dead. Hitting someone who is already down adds a failure, or two on a crit.

**Experience.** You get it when a monster falls, and you keep it after clearing the body.

**The die.** Attacks, death saves and `r` throw a d20 across the screen, and nobody takes damage until it lands. Gold means a natural 20, green a success, purple a miss, red a failed save or a natural 1.

And what it doesn't: hero attacks, spells, advantage and disadvantage, what conditions actually do, and instant death from massive damage are still your job. Monsters have one attack each. An area spell has to be entered target by target. Undo only goes back as far as this session.

## Places and languages

There are six places to fight in: castle, forest, cave, tavern, crypt and shore. You can play in Russian, English, German, Spanish or French. Switching language also translates the log and the names of monsters from the list. Names you typed yourself are left alone.

| ![Forest](docs/forest.svg) | ![Title screen](docs/title.svg) |
|---|---|

## Adding monsters

They live in `monsters.json`. Each entry has these fields:

| Field | Meaning |
|---|---|
| `names` | in the order ru, en, de, es, fr (one is enough) |
| `armor` | armor class |
| `hits` | hit point roll, such as `2d8+2` |
| `dexterity` | used for initiative |
| `attack`, `damage` | attack bonus and damage |
| `xp` | what it's worth |
| `art` | the sprite, up to 24 rows of 22 characters, or `[]` to use a hero's |

Drawing a sprite is easier than it sounds. Each character is a pixel and `.` is see-through. The letters stand for colours (`k` outline, `w` white, `g` green and so on); the full set is in `INKS` and `RGB` in [assets/art.blood](assets/art.blood). Two rows of pixels fit into one line of the terminal.

## Working on it

| Folder | Contents |
|---|---|
| `domain/` | dice, turn order, monsters, combat rules |
| `app/` | session state, keys, actions, log, animation |
| `view/` | drawing the screens |
| `storage/` | save file and preferences |
| `assets/` | pixel art and translations |
| `tests/` | tests, grouped by layer |

`domain/` does not depend on the other folders. Keys change the session and return an effect; `app/effects.blood` carries it out, and `view/` only reads the session.

```sh
blood check
blood test
blood lint
```

## Credits

Monster statistics and condition names come from the System Reference Document 5.1 (Wizards of the Coast LLC), licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/legalcode). This project is not affiliated with Wizards of the Coast.

## License

The code is under the [MIT License](LICENSE). The monster statistics and condition names listed under Credits keep their CC BY 4.0 license.
