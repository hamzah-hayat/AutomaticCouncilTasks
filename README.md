# Automatic Council Tasks

**Version 1.3.0 for Crusader Kings III 1.21.2 (Florin)**

Assign your Court Chaplain to Convert Faith, your Marshal to Increase Control, or your Steward to Promote Culture. After the county is finished, the same councillor looks for another eligible county the following day. The AI keeps its usual behaviour.

- **Convert Faith** follows the game's conversion rules, including differences in rite, religious protections and struggle restrictions.
- **Increase Control** continues until the county reaches its own control baseline and has no corruption left. Removing corruption can lower control, so the Marshal may still have work to do there.
- **Promote Culture** respects culture restrictions from holding court and the Steward's availability for disaster recovery.

You can stop the automation by switching tasks before the current county is finished. If you give the councillor another assignment during the one-day wait, the mod leaves it alone. If no county qualifies, the councillor stays on their default task. Assign a county manually to start again.

## Which county comes next?

The first group with an eligible county wins.

1. Your capital.
2. Other counties you hold personally.
3. Capitals of your direct vassals, starting with the highest eligible rank.
4. Capitals of indirect vassals, taking the highest eligible rank under each direct vassal.
5. Other counties in your sub-realm.

Within a group of eligible counties, the Chaplain and Steward prefer the highest popular opinion. The Marshal prefers the highest current control.

## Installation and compatibility

Subscribe to [Automatic Council Tasks on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3604126943) and enable it in your CK3 launcher playset. For a manual installation, create a local mod in the launcher and copy the contents of this repository into its mod folder. Enable only one copy.

The mod overrides three council tasks in full. Other mods that replace the same definitions can conflict.

- `task_conversion`
- `task_increase_control`
- `task_promote_culture`

## Credits

Created by Chickenboy. Based on the Auto convert / promote / control mods by slaneche.
