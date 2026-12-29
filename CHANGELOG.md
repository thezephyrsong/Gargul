# Gargul SoftRes+

Gargul with extra Softres.it bad luck protection handling and WoW Forever raid group improvements, based on Gargul 8.1.9. Everything else that changed upstream is listed on the [Gargul releases page](https://github.com/papa-smurf/Gargul/releases).

## 8.1.9SR+

### New
- Softres bad luck protection: new setting "Apply to normal /roll" in the Softres settings (off by default). A plain 1-100 roll on an item a player reserved automatically gets their bonus for that item and counts as a boosted (BR) roll
- The bonus follows your boosted roll system (increased range, increased maximum or fixed) and respects the reserve threshold
- Rolls that fall in an offspec or +1 bracket are never converted
- Softres bad luck protection: new setting "Improved bonus tracking" (off by default). Only the bonus counts as spent instead of the full roll value, the winner's highest roll decides which bonus is consumed, and undoing or reassigning an award gives the bonus back to the original winner (item bonus and shared pool) without charging the new winner
- New setting "Announce winning roll" in the awarding loot settings (off by default): award messages include the winning roll's type, amount and range
- Raid groups (/gl groups): new "Groups:" field to import only some groups of a Raid-Helper export or Wowhead link, for example 5-8 or 1,3,5-6. The kept groups are renumbered from 1, so one 40 man signup can feed two 20 man raids. Tanks outside the kept groups are dropped. An invalid value imports nothing, so a typo can't invite the whole signup

### Fixed
- WoW Forever: first and last names are kept together when importing raid groups from a space separated Raid-Helper list
- WoW Forever: sorting groups, assigning tanks and the "Who's Missing" check now work with full names
- Importing a Wowhead link now saves the roster, so Invite and Apply Groups no longer use the previous one
