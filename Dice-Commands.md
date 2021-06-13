Here's a complete description of dice commands available in the bot.

---
### .choose
- **Description:** Choose one frome a given set of options.
- **Usage:**
```
      .choose [option 1]|[option 2]|...|[option n]
      .choose apple|banana|grapes|peach
```
- **Permissions**:  Everyone.
---
### .roll
- **Description:** Lets you roll N group of dice with N modifiers to total value, also shows you the rolls result separately for your convenience.
- **Usage:**
```
      .2d20+2-1
      .1d20-5,1d20+2
      .roll 1d20
      .roll 3d6,2d10-4
```
- **Permissions**:  Everyone.
---

### !vtm
- **Description:** Roll specific dices for Vampire The Masquerade (VTM). Returns the total number of successes, the result for each dice (normal & hunger) and the evaluation for a "possible bestial failure", a "full bestial failure" or a "messy critical".  
- **Usage:**
```
      !vtm [Dice pool] [hunger]
      !vtm 6 2
```
- **Permissions**:  Everyone.
---