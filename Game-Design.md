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

## Mission state

* Missions will be multiple stages generated based on categories
* Each category will define the possible outcomes of the stage
** i.e. a blue stage may have 10% chance combat with "Pirate Level 2", 20% chance combat with "Pirate Level 1", "40% Level 1 Loot", "30% Random Event Level 1"

## Combat state

* Enemy presented
* Select actions
** Select offensive
** Select defensive
* Reveal both 
* Offensive and defensive actions executed
** Player defensive is played against opponent offensive
** Opponent defensive is played against player offensive
** Damage calculated
* If either side destroyed end combat
* If not action is removed
* If all actions played:
** Player given opportunity to run or use item or continue fight
** All actions refresh
* Next turn

The AI will always play the same order of actions based on the seed i.e. if you encounter a "Pirate sloop" twice it will do the same actions each round in each encounter

If the player wins, the closer the opponents HP is to zero the better their loot

### Offensive/Defensive stats

Defensive points negate offensive points. If the type is opposing it the defensive point count for double. If the type is changed. All numbers are floor functioned so 1.99 damage is dropped to 1 damage

| Offensive | Absorb | Deflect | Evade |
| ------- | ----- | ------- | ----- |
| Energy  | 2x | 1x | 1/2x |
| Kinetic | 1x  | 2x | 1/2x |
| Missile | 1/2x | 1x | 2x |

Base -  Inate level of ship, typically small amount
Boost - action/item given

### Example

Player ship starts with 10 hp and no base stats
"Pirate sloop" starts with 3 hp and no base stats
Player uses ->

Rail cannon -> Apply 4 Kinetic
Evasive manuevers -> Apply 2 Evade

Pirate uses -> 
Rack Salvo -> Apply 5 Missile
Forward Shields -> Apply 3 Evade

Player damage is -> 5 Missile - 2 x 2 Evade = 1 Damage
Pirate damage is -> 4 Kinetic - 3 x 1/2 Evade = 3 Damage

Player is left with 9hp
Pirate is left with -1hp

Pirate is destroyed

## Data map

```mermaid
mindmap
    root((Structure))
        Game
            Character Name
            Seed
        Ship
            Actions
            Items
            Current Hitpoints
            Stats
                Max Hitpoints
                Absorb
                Evade
                Deflect
        Enemies
            Name
            Actions
            Stats
                Max Hitpoints
                Absorb
                Evade
                Deflect
        Combat Actions
            Offensive/Defensive
            Effect
        Combat Instance
            Player
                Actions Played
            Opponent
                Enemy Info
                    Name
                    Actions
                    Stats
                        Max Hitpoints
                        Absorb
                        Evade
                        Deflect
            


```