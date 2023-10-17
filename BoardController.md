## Constructor

| Argument Properties | Type | Default | Description |
| --- | --- | --- | --- |
| graphicsEngine | GraphicsEngine | null | Graphics engine used to draw the graphics, duh. | 


## Properties

| Name | Type | R/W | Description |
| --- | --- | --- | --- |
| field | Field | R/O | The physical field itself. Contains all the items (road and other) used in the game |
| graphicsEngine | GraphicsEngine | R/O | The Graphics Engine used to draw the graphics. Still duh. |


## Methods
| Name | Arguments | Description |
| --- | --- | --- |
| newBoard() | n/a | Builds a new Field, with no items added. |
| insertItem(item, position) | item (Item, Required) | The item to place on the board |
| | position (ItemPosition, Required) | The position on the field | 
| getItem(id) | id (any, required) | Gets the item associated with the id. |
| | | Returns the **Item** or **null** if not found. |
| removeItem(item) | item (Item, required) | Removes the item from the board. |
| | | Return **true** if item removed, **false** if item cannot be found. | 


## Events
