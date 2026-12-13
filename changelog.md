# 2.2.2

- Fixed Camera Offset not applying to Cube & Robot or when Free Mode is enabled (regression)
- Fixed Player 2 StartPos being visible when created in PlayLayer

# 2.2.1

- Changed Create StartPos sprite to have more contrast (sprite by Alphalaneous)
- Fixed missing info in mod.json

# 2.2.0

- Major refactor
- 2.2091 and Geode v6 Support
- Added settings to change linked StartPos colors
- Added setting to automatically set new start positions to "Online"
- Added setting to migrate data to 2.2091
- Fixed Wave & Swing gamemodes being available in Platformer Mode
- Fixed Create StartPos button / keybind not accounting for Camera Offset trigger
- Fixed Create StartPos button / keybind setting wrong rotation for duals
- Reworked UI to fit with RobTop's design
    - Removed multi ui selection
- Filled in missing functionality in RobTop's Create StartPos menu
- Removed obsolete features that were added in 2.209(1):
    - Free Mode
    - Y Velocity
    - Mirror fix
    - Copy Paste fix

# 2.1.3

- Fixed Selector crash

# 2.1.2

- Fixed selector not working with Better Touch Prio installed

# 2.1.1

- Added multiple menu design options
- Fixed wrong speed being highlighted in Player 2 Start Pos

# 2.1.0

- Redesigned menu
- Added rotation
- Fixed velocity not always applying correctly to Player 2

# 2.0.8

- Fixed offset bug when entering portals in dual mode

# 2.0.7

- Fixed Camera Offset not applying to Cube & Robot
- Fixed Camera Offset not being set by Create StartPos button / keybind
- Fixed memory leak

# 2.0.6

- Fixed Camera Offset having no effect when Free Mode is enabled
- Fixed Free Mode not being set by Create StartPos button / keybind
- Fixed memory leak & subsequent game freeze

# 2.0.5

- Fixed crash when creating linked StartPos in levels with >80k objects

# 2.0.4

- Fixed undo crash

# 2.0.3

- Fixed keybind setting ABI change
- Fixed a couple potential rare crashes

# 2.0.2

- Geode v5.0.0-beta.1 Support
- Re-added Create StartPos Keybind
- Removed Custom Keybinds dependency

# 2.0.2-beta.2

- Geode v5.0.0-alpha.2 Support

# 2.0.2-beta.1

- 2.2081 and Geode v5.0.0-alpha.1 Support
- Fixed crash when using Create StartPos button / keybind in levels with >80k objects
- Fixed camera offset only applying on first attempt
- Fixed select outline being larger
- Temporarily removed Create StartPos keybind (waiting on Custom Keybinds)

# 2.0.1

- Fixed linked start position data not getting properly cleaned up when switching levels

# 2.0.0

- Complete rewrite
- Fixed Target Channel not being set by Create StartPos button / keybind
- Fixed certain dual combinations having wrong border size
- Fixed being able to place start positions even when not playtesting
- Fixed first attempt from StartPos counting as 3 attempts
- Made Custom Keybinds dependency optional

# 1.3.6

- Added keybind to create StartPos

# 1.3.5

- Added setting to hide Create StartPos button

# 1.3.4

- Added velocity input
- Added Create StartPos button
- Fixed Area Trigger lag

# 1.3.3

- iOS Support

# 1.3.2

- Delete linked StartPos when base StartPos is deleted

# 1.3.1

- Fixed level settings crash

# 1.3.0

- Added dual StartPos linking
- Added border offset input
- Added free mode toggle
- Fixed copying start positions not retaining settings

# 1.2.6

- Geode 4.0.0 Support

# 1.2.6-alpha.1

- 2.2074 and Geode 4.0.0-alpha.1 Support

# 1.2.5

- Made mirror instant
- Fixed crash

# 1.2.4

- Fixed mirror toggle

# 1.2.3

- Geode 3.0.0 Support

# 1.2.2

- Fixed android crash

# 1.2.1

- Geode 3.0.0-alpha.2 Support

# 1.2.0

- Refactor
- 2.206 and Geode 3.0.0-alpha.1 Support

# 1.1.0

- Refactor

# 1.0.2

- Removed hardcoded positions

# 1.0.1

- Added android support

# 1.0.0

- Initital Release
