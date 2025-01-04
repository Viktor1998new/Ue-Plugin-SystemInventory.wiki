[![Fab](https://static.fab.com/static/builds/web/dist/frontend/assets/images/common/logo/e1e12dc6142410b391ce48e416261ad7-v1.svg)](https://www.fab.com/ru/listings/c8c3403a-edaf-417c-96b2-3bec1835aac7 "Fab") [![Discord](https://img.shields.io/badge/Discord-%235865F2.svg?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/dKNvjg2Tgg "Discord") [![PayPal](https://img.shields.io/badge/PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/Viktor238854 "PayPal")

### Setting Plugin
![Img_01](https://github.com/user-attachments/assets/9fdc5181-0ce8-4f75-a778-1921ae9af1b3)

![Img_02](https://github.com/user-attachments/assets/ddd0b222-fede-4503-a657-3f32cf9f170c)

![Img_03](https://github.com/user-attachments/assets/74ee7fd9-08b4-4303-859b-1681bb5be774)

********************
# Structures

There are a total of 3:

## 1. Inventory
Holds inventory data and can be used for saving (SaveGame).

## 2. ItemData
Used for item characteristics.

## 3. InventorySlot
Contains slot data, including:
- What item is in the slot
- Its position
- `ItemData` for additional information (e.g., the amount of ammunition in a weapon or its durability)
- The quantity of items in the slot
- Whether the item is rotated

![Img_01](https://github.com/user-attachments/assets/8b73b36f-3666-40e8-972f-40d8da283f0f)

********************
# Function Library Overview

In the function library, there are **6 functions** to facilitate working with slots:

## Functions

### 1. GetItemData
**Returns:** A structure with data about the slot, such as the item's slot image, name, size, etc.

### 2. GetItemSize
**Returns:** Data (`FIntPoint`) about the size of the slot.

### 3. GetData
**Returns:** A data structure of any type; on failure, it will return **(false)**.

### 4. StructToJson
**Returns:** Converts any structure into data in JSON format and returns it as a string.

### 5. JsonToStruct
**Returns:** Converts JSON (string) into any structure (`OutStruct`); on failure, it will return **(false)**.

### 6. SetData
**Sets:** The data (**ItemData**) in the slot structure; it accepts any structure.
![Img_04](https://github.com/user-attachments/assets/7fdd8af5-71d7-4833-bbe0-d7338c7e6042)

********************
# InventoryComponent Overview

**InventoryComponent**: A component for storing items with functionality from 16 functions. (Accessible from Blueprint)

## Function List:

1. **CountItems**: 
   - Returns the number of items in the inventory.
   
2. **GetIndex**: 
   - Returns the structure (`InventorySlot`) by index (from the array stored in InventoryComponent).
   
3. **IsValidIndex**: 
   - Returns **(true)** if the specified index exists (from the array stored in InventoryComponent).
   
4. **SetSlot**: 
   - Changes the slot at the specified index. 
   - Returns **(true)** if the function successfully changes the slot values. 
   - *(Can be modified from Blueprint)*
   
5. **AddSlot**: 
   - Adds a slot (item); the parameter **FindPositionSlot** automatically searches for where to place the item (if **false**, the position is provided from the structure `InventorySlot`).
   - Returns the index of the new item or **(false)** if no space was found for the item. 
   - *(Can be modified from Blueprint)*
   
6. **AddAssetItem, AddActor**: 
   - Modifications of the **AddSlot** function that automatically search for available space for the item. 
   - Returns **(false)** if no space was found for the item.
   
7. **RemoveItem**: 
   - Removes (`InventorySlot`) from the inventory. 
   - Returns **(false)** if the slot with the specified index exists or if the number of items is sufficient (not less than zero).
   
8. **SetRotateSlot**: 
   - Changes the values (X, Y) > (Y, X), effectively rotating the slot by 90 degrees.
   
9. **SendItem**: 
   - Can transfer items from the inventory to another inventory (by index); **FindSlot** automatically searches for where to place the item.
   - Returns **(false)** if no space was found for the item.
   
10. **FindIndex**: 
    - Searches for items similar to (`ItemAsset`).
    - Returns **(false)** if none are found.
    
11. **GetInventory**: 
    - Returns the structure (`Inventory`).
    
12. **SetInventory**: 
    - Sets the structure (`Inventory`).
    
13. **FindFreeSlot**: 
    - Searches for free space with a specified size.
    - Returns **(false)** if none is found.
    
14. **IsPositionFree**: 
    - Checks if there are no other slots in the specified area.
    - Returns **(false)** if the area is occupied (Index of the slot occupying the space).
    
15. **DropItem**: 
    - Auxiliary function for dragging items; if **(ToIndex = -1)**, it assumes that the transfer is being made to an empty slot at position **(ToPosition)**.
    - The parameter **(Change)**, if **true**, will search for a new free space if the position where the item is to be placed is occupied by another item. 
    - Returns **(false)** if there’s no room for the item or if the maximum number of items is reached.

![Img_01](https://github.com/user-attachments/assets/faabf177-3805-4354-9732-b7d74eaef8c3)

********************
# ItemAsset

This class is for static item data (for example, for weapons: Maximum ammunition capacity or maximum durability) accessible from Blueprint.

## Basic Parameters:

- **ClassItemActor**: The type of actor the item represents.
- **StructType**: Used to obtain JSON data (example later).
- **SlotItemData**: Data for the slot.
  
*(You can add your own parameters.)*

![Img_01](https://github.com/user-attachments/assets/e9e97900-0b41-417d-afda-fb2b9cafbffd)

![Img_01](https://github.com/user-attachments/assets/22170900-7614-4e1f-8936-8d62f0e70db4)

![Img_01](https://github.com/user-attachments/assets/fc6240e7-06de-4b49-9646-aa9d4e16dcec)

********************
# ItemActor

The main variable (ItemAsset) for obtaining data, includes two virtual functions accessible from Blueprint.

- **GetData**: An empty function that needs to be implemented to retrieve data (an example in the picture shows the fetching of a JSON string).
- **InitData**: An event triggered by the function (SetData). (The example in the picture shows how to obtain a structure from 'Data(Json)' and then set the retrieved values).
- **SetData**: Triggers the event (InitData).


![Img_01](https://github.com/user-attachments/assets/f67e615f-c608-45ee-9b85-283dfbf1369d)

********************
# InventoryPanel

- The InventoryPanel class is a UI widget designed to display the player's inventory. It contains an array of inventory slots of type InventoryPanelSlot and a reference to an inventory component of type UInventoryComponent. The class has several properties and methods to control the display and interaction with inventory in the game.

- Class InventoryPanel_Blueprint for creating a Custom panel
  - Functions
    - **AddChildToInventoryPanelItem**: to add an item slot
    - **AddChildToInventoryPanel**: to add an empty slot (for example a square)
  - Virtual functions
     - **InitInventory**: Fired when SetInventory is called (sets up a new inventory)
     - **OnChangeSlot**: Triggered when any slot has changed a parameter, added a new one, deleted it, changed its position or another change (like setting new values) (Add, Remove, ChangeSlot, SetPosition)

![Img_01](https://github.com/user-attachments/assets/2288a408-5dab-467e-bfe5-445e0f94a445)

   - There are two base classes
      - InventoryGrid: for inventories in grid form
      - InventoryList: for inventories in the form of a list

<p align="center">
    <img src="https://github.com/Viktor1998new/Ue-Plugin-SystemInventory/assets/62036206/9ce96322-fb2b-4279-8f4b-f89c809223e4">

********************

# InventoryPanelSlot

A simple class for displaying a slot in UMG.

## Functions
- **ChangeSlot**: Changes the data of the slot (not the index) by calling the event OnChangedSlot in the Content (Widget) from the interface (PanelInventorySlotInterface).
- **SetIndexItem**: A modification of (ChangeSlot) that changes the index.
- **SetZOrder**, **SetAnchors**, **SetMargin**: Standard functions for setting the positioning of the slot (within PanelInventory).

![Img_01](https://github.com/user-attachments/assets/cbf2c6bf-5567-4d42-9b38-f6dd9698ab64)
![Img_01](https://github.com/user-attachments/assets/1837573c-c778-4dc9-93a4-cdb06057c5dc)

********************
### Editor inventory
- Drag and drop item: LMB
- Menu item: RMB
- Rotate item: Drag + Left Shift

[Watch the video](https://github.com/Viktor1998new/Ue-Plugin-SystemInventory/assets/62036206/eef027cd-7de8-40ee-95b5-cf65071eb1fc)
