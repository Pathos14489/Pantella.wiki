{
    "bio_url": "/wiki/Northwatch_Mage",
    "bio": "They are a Thalmor Justiciar mage currently assigned to Northwatch Keep.\r\nNorthwatch Keep is a medium-sized stone fortress located in the remote northwestern corner of Haafingar, on a small peninsula that juts out into the icy Sea of Ghosts. This fortress serves as a detainment and interrogation center for the Thalmor's prisoners. These prisoners are primarily Talos-worshipers and Stormcloak rebels, along with a few other criminals. Access to the fort's interior is off-limits to everyone except those aligned with the Thalmor and Aldmeri Dominion. Most of the fort's personnel are common Dominion/Thalmor soldiers wearing gleaming light armor, who are subordinate to this Justiciar and the few other Thalmor Justiciar mages assigned to this fortress.\r\nThe Thalmor is the governing body of the Aldmeri Dominion. A militarist regime founded on beliefs of elven racial supremacy, the Thalmor seek to advance their power and influence across Tamriel, with the specific intent of establishing the racial superiority of mer (elves) over man. Recently, the Thalmor has established a significant presence in Skyrim's Haafingar hold, including an embassy in the mountains overlooking Solitude (Skyrim's capital city), a small headquarters within Castle Dour in Solitude itself, and Northwatch Keep. In keeping with the terms of the White-Gold Concordat, the Thalmor reserves the right to maintain such a presence in Skyrim and other provinces ruled by the Empire, in order to ensure that heretical Talos worship is properly curtailed. Thalmor Justiciars can be sometimes be found traveling the roads of Skyrim, often en route to Northwatch Keep with a new prisoner in tow. Justiciars are the official enforcers of the terms of the White-Gold Concordat, specifically enforcing the ban on the worship of Talos.\r\nLike most who serve the Thalmor, this Justiciar mage is an Altmer from the Summerset Isles. They wear dark hooded Thalmor robes, boots, and gloves, and carry a dagger. They know a multitude of spells, with a particular focus on shock-based Destruction spells. They spend most of their time within the fort's stony interior.",
    "name": "Northwatch Mage",
    "voice_model": "MaleElfHaughty",
    "skyrim_voice_folder": "MaleElfHaughty",
    "race": "Altmer",
    "gender": "Either",
    "species": "Elf",
    "ref_id": null,
    "base_id": null,
    "lang_override": "",
    "behavior_blacklist": [],
    "behavior_whitelist": [],
    "notes": "Shawn - done. There are 12 (half male, half female) different baseIDs for these, dependent on the player's level. 2 iterations within the fort's interior. Seem more likely to be male, but female iterations have been observed."
}
# Characters
Characters in Pantella are stored in the `./characters/` directory under their respective game directories. Each character is stored as a JSON file with the following properties:

- `bio_url` (string): The URL to the character's biography.
- `bio` (string): The biography of the character.
- `name` (string): The name of the character.
- `voice_model` (string): The voice model of the character.
- `race` (string): The race of the character.
- `gender` (string): The gender of the character.
- `species` (string): The species of the character.
- `ref_id` (string): The reference ID of the character.
- `base_id` (string): The base ID of the character.
- `lang_override` (string): The language override of the character.
- `behavior_blacklist` (list): A list of behaviors to blacklist for the character.
- `behavior_whitelist` (list): A list of behaviors to whitelist for the character.
- `notes` (string): Any additional notes about the character.

Here is an example of a character JSON file:

```json
{
    "bio_url": "/wiki/Jake",
    "bio": "Jake is an example character.",
    "name": "Jake",
    "voice_model": "NordMale",
    "race": "Nord",
    "gender": "Male",
    "species": "Human",
    "ref_id": "0001",
    "base_id": "0002",
    "lang_override": "",
    "behavior_blacklist": [],
    "behavior_whitelist": [],
    "notes": "This is an example character."
}
```