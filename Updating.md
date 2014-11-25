**Note: this document is meant for developers who have an interest in pyfa development.**

Each time EVE is updated, pyfa may need to be updated too. Here is the general release process:

1. Dump EVE data to JSON using Phobos
2. Convert JSON to SQLite database
3. Compare new SQLite database to old release database and generate a diff file
4. Update pyfa with new effects and database
5. Generate headers for effect files
6. Generate release distributables
 
This document covers everything, but only briefly touches on how to write an effect file. To do that, you must have experience with the python language and how pyfa handles effects (look at existing effects to get an idea)

### Prepping data (steps 1-3)
There is a script, `scripts/prep_data.py`, that automates steps 1-3. For this to work, you must edit the file with the correct path to [Phobos](https://github.com/DarkFenX/Phobos) so that the script can import and use the Phobos modules. 

Before you begin, ensure that `pyfa/staticdata/eve.db` is the old database that you wish to compare the new database with.

Afterwards, it's as simple as running this command:

`python prep_data.py -e path/to/eve -d path/to/dump`

Where `path/to/eve` is your EVE Online installation directory, and `path/to/dump` is the directory you wish to dump the JSON files to. Optional arguments include `-s` if you are dumping and comparing new SISI data (as opposed to TQ), and `-c path/to/cache` if it fails to automatically find your EVE cache directory

Example in Linux dumping TQ data with a custom `.wine` directory (thus auto-finding cache does't work):
> $ python prep_data.py -e "~/.wine_eve/drive_c/Program Files/CCP/EVE/"  -c "~/.wine_eve/drive_c/users/"$USER"/Local Settings/Application Data/CCP/EVE/c_program_files_ccp_eve_tranquility/" -d ~/Desktop/phobos_dump_tq

Example in Windows dumping SISI data
>python prep_data.py -e D:\EVESISI -d ~\sisi-dump -s

Once completed, it will generate a lot of JSON file as well as `eve.db` and `diff.txt` in the directory you supplied for `-d`. `eve.db` is the new database file with new modules, ships, attributes, etc. `diff.txt` is the difference of the old and new database file. If this file is empty, then pyfa does not need to be updated - simply bump version if neccessary and create distributives. Otherwise, use diff file as a guidline for updating pyfa.

**Note:** `prep_data.py` uses other scripts found in the `scripts` directory to do it's work, so if you're interested in only one step of the three, it's best to use the individual script.

### Update pyfa (step 4)

#### Database

Copy new `eve.db` into staticdata folder of pyfa.

#### Effects

Go through diff file. For each item with added effects, you should verify already implemented effects or implement missing ones. Let's take Rubicon 1.3's Breacher change as example:

    [*] Breacher
      [-|y] shipSmallMissileEMDmgMF2
      [-|y] shipSmallMissileExpDmgMF2
      [-|y] shipSmallMissileKinDmgMF2
      [-|y] shipSmallMissileThermDmgMF2
      [+|n] shipMissileRoFMF2
      [*] agility: 3.16 => 3.18
      [*] maxVelocity: 350.0 => 360.0
      [*] powerOutput: 35.0 => 37.0
      [*] shipBonusMF2: 5.0 => -5.0

Here damage bonus was replaced with rate of fire bonus. So, what exactly does new effect do? To find it out, you can use trait description, but translating words into filter is ambiguous. Thus, i prefer to use small script for new [Eos](https://github.com/DarkFenX/Eos):

    if __name__ == "__main__":
    
        import argparse
        import json
    
        from eos import Eos
        from eos.const.eos import *
        from eos.data.data_handler import JsonDataHandler
    
        parser = argparse.ArgumentParser(description="Figure out what actually effect does")
        parser.add_argument("-e", "--effect", type=str, required=True, help="effect name")
        args = parser.parse_args()
    
    
        with open('/home/dfx/src/eve/eos/data_folder/phobos/dgmattribs.json', mode='r') as file:
            dgmattribs = json.load(file)
    
        with open('/home/dfx/src/eve/eos/data_folder/phobos/dgmeffects.json', mode='r') as file:
            dgmeffects = json.load(file)
    
        with open('/home/dfx/src/eve/eos/data_folder/phobos/invtypes.json', mode='r') as file:
            invtypes = json.load(file)
    
        with open('/home/dfx/src/eve/eos/data_folder/phobos/invgroups.json', mode='r') as file:
            invgroups = json.load(file)
    
        attr_id_name = {}
        attr_id_penalized = {}
        for row in dgmattribs:
            attr_id_name[row['attributeID']] = row['attributeName']
            attr_id_penalized[row['attributeID']] = 'not penalized' if row['stackable'] else 'penalized'
    
        effect_id_name = {}
        for row in dgmeffects:
            effect_id_name[row['effectID']] = row['effectName']
            if row['effectName'] == args.effect:
                effect_id = row['effectID']
                break
    
        type_id_name = {}
        for row in invtypes:
            type_id_name[row['typeID']] = row['typeName']
    
        group_id_name = {}
        for row in invgroups:
            group_id_name[row['groupID']] = row['groupName']
    
        dataHandler = JsonDataHandler('/home/dfx/src/eve/eos/data_folder/phobos/')
        engine = Eos(dataHandler, name='eos', storage_path='~/src/eve/eos/data_folder/', make_default=True)
    
        effect = engine._cache_handler.get_effect(effect_id)
        modifiers = effect.modifiers
        mod_counter = 1
        indent = '  '
        print('effect {}.py - build status is {}'.format(args.effect.lower(), EffectBuildStatus(effect.build_status).name))
        for modifier in modifiers:
            print('{}Modifier {}:'.format(indent, mod_counter))
            print('{0}{0}state: {1}'.format(indent, State(modifier.state).name))
            print('{0}{0}context: {1}'.format(indent, Context(modifier.context).name))
            print('{0}{0}srcattr: {1}'.format(indent, attr_id_name[modifier.source_attribute_id]))
            print('{0}{0}operator: {1}'.format(indent, Operator(modifier.operator).name))
            print('{0}{0}tgtattr: {1} ({2})'.format(
                indent,
                attr_id_name[modifier.target_attribute_id],
                attr_id_penalized[modifier.target_attribute_id])
            )
            print('{0}{0}location: {1}'.format(indent, Location(modifier.location).name))
            try:
                filter_type = FilterType(modifier.filter_type).name
            except ValueError:
                filter_type = None
            print('{0}{0}filter type: {1}'.format(indent, filter_type))
            if modifier.filter_type is None or modifier.filter_type in (FilterType.all_, FilterType.skill_self):
                pass
            elif modifier.filter_type == FilterType.skill:
                print('{0}{0}filter value: {1}'.format(indent, type_id_name[modifier.filter_value]))
            elif modifier.filter_type == FilterType.group:
                print('{0}{0}filter value: {1}'.format(indent, group_id_name[modifier.filter_value]))
            mod_counter += 1

Just make full phobos data dump for it and fix paths, and you should be fine. Now, let's run it:

    $ python3 getmods.py -e shipMissileRoFMF2
    effect shipMissileRoFMF2, build status is ok_full
      Modifier 1:
        state: offline
        context: local
        srcattr: shipBonusMF2
        operator: post_percent
        tgtattr: speed (penalized)
        location: ship
        filter type: skill
        filter value: Missile Launcher Operation

It shows that this effect is completely passive (applied regardless of item state), it takes value of shipBonusMF2 attribute and boosts (multiplies by 1 + value/100) attribute speed of all items which have skill Missile Launcher Operation in its skill requirements (as root node of skill requirement tree). Target attribute is stacking penalizable, but here it doesn't make any difference, because attribute modifications coming from ship are immune to stacking penalty. Now, let's implement an effect:

    $ cat eos/effects/shipmissilerofmf2.py
    type = "passive"
    def handler(fit, ship, context):
        level = fit.character.getSkill("Minmatar Frigate").level
        fit.modules.filteredItemBoost(lambda mod: mod.item.requiresSkill("Missile Launcher Operation"),
                                      "speed", ship.getModifiedItemAttr("shipBonusMF2") * level)

After you've finished writing new effects, remove effects which are no longer used. You can identify them using eos/utils/scripts/effectUsedBy.py script:

> $ python3 effectUsedBy.py --database=../../../staticdata/eve.db

It also goes through effects' .py files and prints by which items this effect is used, which eases maintenance and testing.

### Finishing touches (step 6)

#### Market tweaks
If there are items that were added to the client but are not available in game (such as test or dev items), you should add them to the `ITEMS_FORCEPUBLISHED` dictionary in `pyfa/service/market.py` with a `False` value.

pyfa should not allow skinned ships to be fitted. pyfa does this by converting any import that is a skinned ship to it's base hull on import. If skined ships have been added, please ensure that these are added to the dictionary located in `pyfa/service/conversions/skinnedShips.py`.

#### Versioning
Open `pyfa/config.py` and update version, tag, expansionName and expansionVersion variables according to [versioning guidelines](Versioning).

#### Distributives

To make distributives for all three platforms, you will need clean version of pyfa and its skeletons. It is a good idea to store them in separate read-only folders:

> $ git clone https://github.com/DarkFenX/Pyfa.git pyfa-ro

> $ git clone https://github.com/DarkFenX/Pyfa-skel.git pyfa-skel

Each time before you're going to make distributive, make sure these copies are updated, are on correct branch, and run `git clean -fdx` in both to ensure the repository is free of any extra data.

Generating the distributives is simple:

`python scripts/dist.py -zw -b /path/to/pyfa-ro -s /path/to/skel -d /path/to/destination`

`/path/to/pyfa-ro` is the path to your read-only, cleaned pyfa repository (it is essential that this is not your working copy!), `/path/to/skel` is where your skeleton root is located, and `/path/to/destination` is where the generated packages are sent. The `-z` option zips the packages for flexability - remove flag if you would like `.tar.bz2` instead. The `-w` option also builds the Windows installer file - to use this feature you must have the correct path to Inno Setup in `scripts/dist.py`. You must also have WINE if not generating it on a Windows platform.

You may also use `-p` which is a comma-separated list of platforms to build for if you don't wish to build for all platforms (defaults to all: `win,src,mac`)

Congrats, pyfa has been updated!
