**Description**
User must be able to save and load created presets.

**Preconditions**
*  User is logged in with sysadmin priviliges
*  User is on a dataset page
*  User has created a preset as said in [UC#6](https://github.com/timotoots/laastutabloo/wiki/Use-Case-6)

**Primary actor**

User

**Main scenario**
1. User clicks the "SAVE" button
2. User is prompted for a name for the subset preset
3. User enters the desired name and clicks "OK"
4. New preset is saved 

**Alternative scenarios**
* User picks already saved subset presets from a drop-down menu and clicks "LOAD", the preset is then loaded.
* User enters a name that's already taken - user is prompted whether to overwrite the existing preset.

tasks: [#48](https://github.com/timotoots/laastutabloo/issues/48)

tests: 