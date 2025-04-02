```mermaid
classDiagram
    class InventoryConsoleView {
        +List<Item> inventory
        +Item selectedItem
        +void displayInventory()
        +void selectItem(Item item)
        +void removeItem(Item item)
    }

