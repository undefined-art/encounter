# encounter

[![CI](https://github.com/undefined-art/encounter/actions/workflows/ci.yml/badge.svg)](https://github.com/undefined-art/encounter/actions/workflows/ci.yml)

A terminal combat tracker for tabletop RPG game masters, styled as a 16-bit battle screen. It keeps initiative order, hit points, conditions, monster attacks, death saves and experience.

![The battle screen](docs/battle.svg)

## Build

Requires [Blood](https://blood-lang.org/) 0.0.28 and a terminal of at least 80×24 with 24-bit colour.

```sh
blood build --release -o encounter .
./encounter            # saves to encounter.json
./encounter cave.json  # a separate fight
```

Run it from the project folder, where `monsters.json` is read from. The interface starts in Russian; `l` cycles through Russian, English, German, Spanish and French.

## Usage

`a` adds combatants:

- `goblin 3`: three monsters from the list, with hit points and initiative rolled
- `Lyra 17 24 15`: a hero's name, initiative, hit points and armor class

| Key | Action |
|---|---|
| `n` | next turn |
| `↑` `↓` | select a target |
| `f` | current monster attacks the target |
| `d`, `h` | damage, heal (`7` or `2d6+3`) |
| `s` | death saving throw |
| `c` | conditions |
| `i`, `o` | edit initiative, note |
| `r` | roll dice |
| `a`, `x` | add, remove (`x` twice) |
| `u` | undo, up to 50 steps |
| `e` | end the fight, keeping heroes and experience (twice) |
| `j` | log of the last 200 events (not saved) |
| `b`, `l` | backdrop, language |
| `?`, `q` | help, quit |

Keys also work in the Russian layout.

| ![Conditions](docs/conditions.svg) | ![Log](docs/journal.svg) |
|---|---|
| ![Forest](docs/forest.svg) | ![Title screen](docs/title.svg) |

## Limits

Hero attacks, spells, advantage, the effects of conditions and instant death from massive damage are not modelled. A monster has one attack. Area damage is entered per target.

## Monsters

Entries in `monsters.json`:

| Field | Meaning |
|---|---|
| `names` | ru, en, de, es, fr; one is enough |
| `armor` | armor class |
| `hits` | hit point roll, e.g. `2d8+2` |
| `dexterity` | sets the initiative modifier |
| `attack`, `damage` | attack bonus, damage roll |
| `xp` | experience awarded |
| `art` | up to 24 rows of 22 pixels, or `[]` for a hero sprite |

In `art`, `.` is transparent and other letters are colours from `INKS` and `RGB` in [assets/art.blood](assets/art.blood).

## Development

```sh
blood check
blood test
blood lint
```

| Folder | Contents |
|---|---|
| `domain/` | dice, turn order, monsters, combat rules |
| `app/` | session state, keys, actions, log, animation |
| `view/` | rendering |
| `storage/` | save file and preferences |
| `assets/` | pixel art and translations |
| `tests/` | tests by layer |

`domain/` depends on no other folder. A key press updates the session and returns an effect, which `app/effects.blood` carries out; `view/` only reads the session.

## License

[MIT](LICENSE). Monster statistics and condition names come from the System Reference Document 5.1 (Wizards of the Coast LLC), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode). This project is not affiliated with Wizards of the Coast.
