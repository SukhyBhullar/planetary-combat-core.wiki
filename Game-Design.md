# Game entry

## Create game
1. Enter name
2. Generate/Enter seed

## Load game
1. Select game

# Game cycle

```mermaid
flowchart TD
    Z1((Start)) --> A{Decide action}
    A -->|Mission| B[Select Mission]
    A -->|Shop| B2[Buy Items]
    B2 --> A
    B --> C[Select Actions]
    C -->|Begin mission| D(Next Stage)
    D --> D1[Use Items]
    D1 --> E{"Which Stage Type"}
    E -->|Event| H[Run Event]
    E -->|Combat| F[Execute Combat]
    F --> F2{"Result"}
    F2 -->|Lose| Z2(((Dead)))
    F2 -->|Win| G
    E -->|Loot| G[Select Loot]
    H -->D
    G -->D

```

## Combat state

Select card to play


## Data map

```mermaid
mindmap
    root((Structure))
        Game
            Id
            Character Name
            Seed
        Ship
            Items
            Hitpoints

```