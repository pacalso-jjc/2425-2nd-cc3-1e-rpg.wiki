---
title: Game World
---

classDiagram

    World <|-- Valley : extends                     
    World <|-- Mountain : extends                  
    World <|-- Field : extends                     

    World -- Terrain : contains                    
    Valley o-- River : may have                    
    Mountain o-- Cave : may have                   

    class World {
        +String name
        +int size
        +int width
        +int length
        +List<Terrain> terrains
        
        +void addTerrain(Terrain terrain)
        +void describeWorld()
        +int calculateArea()
    }

    class Terrain {
        +String type
        +String description
        +int width
        +int length
        
        +void describeTerrain()
        +int calculateArea()
    }

    class Valley {
        +boolean hasRiver
        +String valleyName
        +int depth
        +int width
        +int length
        
        +void getRiverInfo()
        +String describeValley()
        +int calculateArea()
    }

    class Mountain {
        +boolean hasCave
        +String mountainName
        +int height
        +int width
        +int length
        
        +void getCaveInfo()
        +String describeMountain()
        +int calculateVolume()
    }

    class Field {
        +String fieldName
        +String vegetationType
        +int width
        +int length
        
        +String getVegetationInfo()
        +void describeField()
        +int calculateArea()
    }

    class River {
        +String riverName
        +int length
        +int flowRate
        +int width
        
        +int getFlowRate()
        +void describeRiver()
    }

    class Cave {
        +String caveName
        +int depth
        +int width
        +int length
        
        +void getCaveDetails()
        +int calculateVolume()
    }