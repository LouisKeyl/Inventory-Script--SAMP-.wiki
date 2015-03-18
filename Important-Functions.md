# Internal Functions

## Data Management
  
  
- **GetPlayerObjectMemory()**    
BaseObjectID - ID of the Base Object   

Returns the memory index (for ObjectInfo) where the PlayerObjectID is stored on the memory.
  
  
- **GetObjectDataMemory()**    
BaseObjectID - ID of the Base Object   

Returns the memory index (for ObjectData) where the Object Base ID is stored on the memory.
  
  
- **GetPlayerObjectDataMemory()**    
PlayerObjectID - ID of the Player Base Object    

Returns the memory index (for ObjectData) where the PlayerObjectID is stored on the memory.
  
  
- **GetActionDataMemory()**    
ActionID - ID of the action.    

Returns the memory index where the action ID is stored on the memory.
  
  
- **GetSlotDataMemory()**    
SlotID - ID of the slot.    

Returns the memory index where the slot ID is stored on the memory.
  
  
- **GetTypeDataMemory()**    
TypeID - ID of the Type.    

Returns the memory index where the action ID is stored on the memory.
 

- **- GetObjectBaseID()**    
PlayerObjectID - ID of the player object.    

Returns the Base Object ID that the Player Object uses.


***
## Player Object Manipulation Functions & Callbacks  
  
  
- **RemoveObjectFromDatabase()**    
ObjectID - ID of the Player Object to Remove    
bool:inventoryerase - If set to true, it will also remove the inventory of that object from objectinventories    

Removes a player object from the database and if specified also it's inventory.

- **MoveObjectToObject()**    
playerid: playerid that called the function, INVALID_PLAYER_ID if none.    
pos: The position where to move the object at. If pos = -1, it will attempt to move the object to the first empty slot inside the DestinationContainer, if it has no room, it then searches for any other container, and if it still has no room, it will drop the object to the ground. If pos = -2, it will attempt to put the object wherever it fits in DestinationContainer, and if it doesn't, do not allow the move at all.     
PlayerObjectID: the ID of the player object to move    
PlayerObjectType: the Type ID of the PlayerObjectID    
SourceContainer: The source container of PlayerObjectID    
SourceType: Type ID of the source container    
DestinationContainer: The player id of the container to move the object to    
DestinationType:  Type ID of the destination container    
NewOwner: Player ID of the new owner    
OldOwner[]: Name of the old owner    
 
This is the main function to move an object to another object.

- **OnObjectMovedAttempt()**    
playerid: playerid that called the function, INVALID_PLAYER_ID if none.    
PlayerObjectID: the ID of the player object to move    
PlayerObjectType: the Type ID of the PlayerObjectID    
SourceContainer: The source container of PlayerObjectID    
SourceType: Type ID of the source container    
DestinationContainer: The player id of the container to move the object to    
DestinationType:  Type ID of the destination container    
NewOwner: Player ID of the new owner    

This is called at the start of MoveObjectToObject, if this returns 0, it stops the MoveObjectToObject, use this callback to check for conditions when moving objects.

- **OnServerObjectMoved()**    
playerid: playerid that called the function, INVALID_PLAYER_ID if none.    
PlayerObjectID: the ID of the player object to move    
PlayerObjectType: the Type ID of the PlayerObjectID    
SourceContainer: The source container of PlayerObjectID    
SourceType: Type ID of the source container    
DestinationContainer: The player id of the container to move the object to    
DestinationType:  Type ID of the destination container    
NewOwner: Player ID of the new owner    

This is called at the end of MoveObjectToObject, use this callback to set all the SpecialFlags and variables needed, as if this was called, the move was successful.

- **InternalSwapObject()**    
playerid: Player that effected the Swap    
ObjectSource: Source of the Selected Object    
SelectedObject: The object that the player has selected (Also First Object, or Object)    
SecondObject: The object the player clicked on    
SelectedObjectType: The type of the selected object    
SecondObjectType: the type of the second object    
SecondObjectSourceType: the type ID of the source of the second object    
SelectedObjectSourceType: the Type ID of the source of the selected object    
SelectedObjectPosition: The position of the first (selected) object    
SecondObjectPosition: The position of the second object    
mem: Memory slot of where the SecondObjectContainer is stored at (this is normally the third variable of GlobalObjectsSlots and ObjectStoredInDroppedContainer, etc.)    

This function is to be used when swapping objects that are in the same containers (hence the internal), as it simply only swaps the positions.

- **SwapObjectWithObject()**    
playerid: Player that effected the Swap    
SelectedObjectSource: Source of the Selected Object    
SecondObjectSource: Source of the object to swap with        
SelectedObject: The object that the player has selected (Also First Object, or Object)    
SecondObject: The object the player clicked on    
SelectedObjectType: The type of the selected object    
SecondObjectType: the type of the second object    
SecondObjectSourceType: the type ID of the source of the second object    
SelectedObjectSourceType: the Type ID of the source of the selected object    
SelectedObjectPosition: The position of the first (selected) object    
SecondObjectPosition: The position of the second object    
mem: Memory slot of where the SecondObjectContainer is stored at (this is normally the third variable of GlobalObjectsSlots and ObjectStoredInDroppedContainer, etc.)    

This function shares the parameters with it's Internal sister; this is to be used when the objects being swapped are in different containers.

- **OnObjectSwapAttempt()**
playerid: Player that effected the Swap    
SelectedObjectSource: Source of the Selected Object    
SecondObjectSource: Source of the object to swap with        
SelectedObject: The object that the player has selected (Also First Object, or Object)    
SecondObject: The object the player clicked on    
SelectedObjectType: The type of the selected object    
SecondObjectType: the type of the second object    
SecondObjectSourceType: the type ID of the source of the second object    
SelectedObjectSourceType: the Type ID of the source of the selected object      

This is a callback, this is called at the start of both Swap functions, if returned 0, it will stop the swap, use this to check for conditions.

**IMPORTANT:** this is also the source of the scripted actions; if you want to create special actions (actions that pop up when you click an object with another object, such as the bullets ones) THIS IS THE PLACE, you will find already done examples inside of this callback.

- **OnObjectSwapped()**
playerid: Player that effected the Swap    
SelectedObjectSource: Source of the Selected Object    
SecondObjectSource: Source of the object to swap with        
SelectedObject: The object that the player has selected (Also First Object, or Object)    
SecondObject: The object the player clicked on    
SelectedObjectType: The type of the selected object    
SecondObjectType: the type of the second object    
SecondObjectSourceType: the type ID of the source of the second object    
SelectedObjectSourceType: the Type ID of the source of the selected object      

This callback is called at the end of both swapping functions, use this to set all the variables as if this was called the swap was successfull.


- **AddObjectToObject()**    
playerid: player that effected the action (can be INVALID_PLAYER_ID)    
object: the player object ID to add to the destination    
dest: the player object ID of the object to add your object to    

Adds an object to the dest inventory

- **RemoveObjectFromObject(playerid, object, source)**    
playerid: player that effected the action (can be INVALID_PLAYER_ID)    
object: the player object ID to remove from the source    
source: the player object ID of the object to remove your object from    

Removes an object from the source inventory


- **OnPlayerClickAction()**    
playerid: player that clicked the action.    
ObjectID: ID of the object that the action was clicked on.    
fActionID: ID of the action clicked.    
fActionName: Name of the action clicked.    
ObjectType: Type of the Object that the action was clicked on.    
ActionObjectUses: Current uses of the object that was clicked on.    
aTotalUses: Total uses of the object that was clicked on.    
Flag1, Flag2, Flag3: SpecialFlags of the base object of the ObjectID    
objectsource: Source of the ObjectID    
SpFlag1, SpFlag2: Player special flags of the ObjectID    
mem1: position of the Object    
mem2: Position of the container in the memory.    

This callback is called when the player clicks an option from the action menu.

- **OnPlayerPutObjectInHand()**    
playerid: ID of the player that put the object on his hand.    
object: ID of the player object that was put on the hand.    
object_type: Type of the player Object.    

Called when the player puts any object on his hand


- **OnPlayerRequestActionList()**    
playerid: ID of the player that requested the action list.    
PlayerObjectID: the ID of the objec that the player clicked.    
memoryslotused: Position of textdraw of the PlayerObjectID (the textdraw index).    
PlayerObjectType: Type ID of the player object.    
Container: ID of the container that was clicked if applies.    
Global: whether the object is global or not.    

Called when the player double clicks an object, or when the player clicks an object with another object and there is an scripted action to happen.

***
### Object & Player Information

- **CountObjectsInInventory()**    
ObjectID: ID of the player object to check.    

Returns amount of objects inside the inventory of the inputted Object Player ID.

- **CountPlayerContainers()**    
playerid: ID of the player to count the containers of.    

Returns amount of containers a plyer owns.

- **GetPlayerContainers()**    
playerid: Id of the player to get the containers of.    

Returns containers of a player as a string, IDs separated by commas.  
_Example: (14,35,18,147,333,322)_

- **IsContainerSlotFree()**    
Container: Player object ID of the container to check.    
Position: Position number (0 to MAX_CARRY_OBJECTS-1)    

Returns 1 if the Slot on the Container is free, 0 if it isn't.

- **CountEmptySlotsAfterPosition()**
Container: Player obejct ID of the container to check.    
Position: Position number (0 to MAX_CARRY_OBJECTS-1)    
 
Returns amount of empty slots inside of Container after Position.

- **FindFirstEmptySlotInContainer()**    
Container: Player object ID of the container to check.    
start (Optional parameter, default = 0): begin from position.    

Returns the first empty slot in the Container, starting from the position (default 0) inputted.

- **CheckIfObjectFitsInObject()**    
ObjectToCheck: Player object ID of the object to check.    
InsideOfObject: Player object ID of the object you want to see if the object fits in.    
NewPosition: The position where you want to check if the object fits in.    

Returns 1 if the ObjectToCheck fits inside of InsideOfObject beginning from NewPosition.

- **CheckIfObjectFitsInPlaceOf()**    
ObjectToCheck: Player object ID of the object to check.    
SecondObject: Player object ID of the object you want to put your object instead of.    
SecondObjectContainer: Player object ID of the container where the second object is stored at.    

Returns 1 if the ObjectToCheck fits in place of the SecondObject that is inside SecondObjectContainer.