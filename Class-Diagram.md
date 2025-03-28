## Setting Class Diagram

```mermaid
classDiagram
    class Setting {
        - String name
        - String description
        - String timePeriod
        - String location
        + getDetails() String
    }
