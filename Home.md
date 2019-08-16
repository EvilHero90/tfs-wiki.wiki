## Revscriptsys
https://github.com/otland/forgottenserver/wiki/Revscriptsys

Revscriptsys is a new way to register your scripts in an easy drag and drop way without the need to register it with xml.  
Basicly you just place your .lua file into `data/scripts/` or any subfolder according to your taste, except for monster files, they go into `data/monsters/lua/`.  
It supports multiple different interface methods to be used in one file (Actions, Moveevents, GlobalEvents, ...) which comes in hand if you do prolonged quests and such which usually would need to be done in different files.  
You certainly have to design your script in a `header` and `footer` way.  
Action `onUse` example:  
```lua
local testAction = Action() -- this would be the `header` first thing we have to write (unless configuration tables and such)

function testAction.onUse(player, item, fromPosition, itemEx, toPosition, isHotkey) -- now we can design the action itself
	return print("We used this item: .." item.itemid)
end

testAction.id(2550) -- the item is a scythe
testAction.register() -- this is our `footer` it has to be the last function executed.
```
### Available methods:
[Action()](#action)  
[CreatureEvent("name")](#creatureevent)  
[GlobalEvent("name")](#globalevent)  
[MonsterType("name")](#monstertype)  
[MoveEvent()](#moveevent)  
[Spell("name")](#spell)  
[TalkAction("words")](#talkaction)  
[Weapon(WEAPON_TYPE)](#weapon)  

***

<a name="action"/>

##### Action()
> **Interface:** <ul><li>onUse</li></ul> 
> **Sub Functions:** <ul><li>id(ids)</li><li>aid(aids)</li><li>uid(uids)</li><li>allowFarUse(bool)</li><li>blockWalls(bool)</li><li>checkFloor(bool)</li></ul>  
> **Returns:** N/A  
> **Example:** 
```Lua
local action = Action()

function action.onUse(player, item, fromPosition, itemEx, toPosition, isHotkey)
	return true
end

action.id(2550)
action.register()
```
> [[To the top]](#wiki-wrapper) **Added in version:** 1.3

***
