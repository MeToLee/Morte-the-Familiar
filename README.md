# Morte the Familiar & Animal Companions (v1.4)

This fan made mod that brings Morte from Planescape: Torment to the Enhanced
Edition games as a Familiar, with optional party familiars and an
optional wolf animal companion.

Supported Games
---------------
- Baldur's Gate: Enhanced Edition (BG:EE)
- Siege of Dragonspear (SoD)
- Baldur's Gate II: Enhanced Edition (BG2:EE)
- Throne of Bhaal (ToB)
- Enhanced Edition Trilogy (EET)
- Icewind Dale: Enhanced Edition (IWD:EE)

(Classic versions are not tested.)

Installation
------------
Extract the archive into your game directory so that `b-morte` and
`setup-b-morte.exe` sit next to `chitin.key`, then run `setup-b-morte.exe`.

The installer asks 2 questions:

1. Who can have a Familiar?
   (Only Player1 gets Morte; other party members get regular familiars.)
   - Player only (Recommended)
   - Player and Mage Classes (Dual and Multi Classes included)
   - Everyone

   Skipping this prompt lets you install only the Animal Companion component.

2. Who can have an Animal Companion?
   - Player only (Recommended)
   - Player and Rangers & Druids (Dual and Multi Classes included)
   - Everyone

To uninstall all installed components at once, run:
  setup-b-morte.exe --uninstall

Features
--------
Morte (Player1 Familiar)
- Scales with Player1 from level 1 to 40, including traps, spellbook abilities,
  and Morte's Chomperang (returning dagger).
- Uses Morte's voice lines, ambient comments, area talks, party banters, and
  boss reactions across BG:EE, SoD, BG2:EE, ToB, EET, and IWD:EE.
- Carries Essence of Not Dying (restores 25 HP, recharges on rest).
- Plays dead when dropped near 0 HP during combat and gets back up once the
  fight ends.
- Can be packed away, talked to, and set to follow automatically.

Regular Party Familiars (Optional, Player2-Player32)
- Unlocked one companion at a time by talking to Morte ("Can you teach me anything?").
  Custom/mod companions only reveal a fallback option when one is in the group.
- Gives alignment-matched regular familiars without using Player1's familiar
  slot or interfering with other familiar mods.
- Call Familiar is usable at will and toggles pack/unpack anytime
  (also recalls a dismissed or downed familiar).
- Clean dialogue: Pet <familiar>, Follow me / Stay here, Nevermind.
- Owner-only refusal (for example, the rabbit ignores you and hops away)
  and Play Dead recovery after combat.

Animal Companion - Wolf (Optional)
- Ask Morte to teach you or teach companions individually (custom/mod companions
  show a fallback option when present; without Morte, newcomers learn automatically).
- Choose one of seven wolves on first summon (permanent choice):
    Ash    (Grey Wolf)
    Frost  (White Winter Wolf)
    Briar  (Dark Brown Vampiric Wolf)
    Dusk   (Dark Grey Dread Wolf)
    Shadow (Black Wolf)
    Amber  (Light Brown Worg)
    Timber (Brown Dire Wolf)
- Uses standard wolf movement and combat sounds.
- Carries three Bones (one in each quick slot, restores 25 HP,
  1 charge each per rest).
- Call Animal Companion is usable at will and toggles send/call anytime
  (also revives/recalls a downed or dismissed wolf).
- Clean dialogue: Pet <Name> (shows current level and stats),
  Follow me / Stay here, Nevermind.
- Includes auto-follow and Play Dead recovery after combat.

Wolf Progression (Level 1 -> Level 40)
- Starts at:  22 HP, AC 10, THAC0 20, 1 APR, saves 20, 0% resistances, +1 attacks
- Level 40:  100 HP, AC  0, THAC0  0, 5/2 APR, saves 10, 25% all resistances,
  +5 attacks (Bite, Claw, Headbutt)
- Howl upgrades automatically as the wolf levels:
    Howl I   (lvl  1-19, 1/day): Enemies -2 THAC0 and damage (30s).
    Howl II  (lvl 20-34, 2/day): Enemies -3 THAC0/damage (30s) and Fear (12s,
                                 Save vs. Spell). Allies get Vocalize, +1 AC,
                                 and +1 to all saves (30s).
    Howl III (lvl 35-40, 3/day): Enemies -4 THAC0/damage (30s) and Fear (18s,
                                 Save vs. Spell at -2). Allies get Vocalize,
                                 Free Action, Fear removal, +2 AC, +2 all saves,
                                 and +10% physical resistance (30s).

Compatibility Notes
-------------------
- SadoEE (Player7-Player32): Supports expanded parties up to 32 members
  (including portrait-slot swaps). Install this mod before SadoEE, as SadoEE
  recommends installing itself last.
- Other familiar mods: Player1's vanilla Find Familiar slot and vanilla FAM*.CRE
  files are left untouched for party familiars and wolves, so other familiar
  mods can be used alongside this mod.
- IWD1_EET: Install Morte after IWD1_EET so his six Icewind Dale area talks
  (Kuldahar, Dragon's Eye, Severed Hand, Lower Dorn's Deep, Lonelywood, and
  Burial Isle) are added using the ID* area codes.
- Ascension, Throne of Bhaal Revisited, and Wheels of Prophecy: No known
  conflicts (each appends to BALDUR25 rather than overwriting it).
- Always start a new game or test carefully after upgrading between major
  versions.

Credits & Contact
-----------------
Created by: MeToLee & MrEyes
Support:    metintatari@gmail.com

This is a fan-made mod. Planescape: Torment, Baldur's Gate, and Icewind Dale
belong to their respective rights holders.
