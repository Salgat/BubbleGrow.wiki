## Understanding the source code

BubbleGrow is designed to be "easier" to understand and is filled with comments to help navigate each section. The basic breakdown of the game is into two sections: the "game state", which holds all information regarding the game and processes the game; and the "GUI" section, which handles everything the player sees, hears, and inputs into the game from his keyboard and mouse.

This walk through is divided by the two sections and covers the source code by the main classes in the source code.

## Game State

The game state handles the game's logic and units, and can run completely on its own (it has no knowledge of the graphics, audio, and input). The game state is divided into 3 major classes: the World, the Players that belong to that World, and the Units that belong to each Player.

### World.hpp

The "World" class manages a single game. It holds references to each Player (including computer players), determines the size of the game world, and has functions that process the entire game world.

#### Important variables
* **std::unordered_map\<uint64_t, std::shared_ptr<Player>> players:** A map that contains each Player reference, access by their unique id.
* **double map_radius:** Determines the size of the game world. Players who leave this area automatically lose all their units and are removed from the game.

#### Important methods
* **void UpdateAndProcess(double duration):** Processes one "cycle" of the game (where duration the length of a single frame in the game).
* **std::shared_ptr\<Player> AddPlayer():** Adds a new Player to the game, automatically assigning it a unique id.
* **std::shared_ptr\<Resources> AddResources(unsigned int amount, float radius, float density):** Adds a "resource Player" to the game, which is a special player type that only exists to create the resource bubbles you see in game.
* **std::shared_ptr\<Unit> FindUnit(uint64_t owner_id, uint64_t unit_id):** A helper function used by other classes to retrieve the reference for a specific Unit based on its unique id.
* **void EndWorld():** This cleans up the game world, removing circular shared pointer references that would normally cause memory leaks. Since both the Player and Unit class also reference World, this has to be manually called instead of being in the destructor.

### Player.hpp

The "Player" class manages the state and actions of each player, including the computers. Each player has a position and Units that follow the position of the player. Additionally, a Player has resources that allow it to buy more Units.

#### Important variables
* **AiType ai_type:** This determines whether the Player's actions are controlled by AI, by the human player, or by nothing.
* **std::array\<Request, static_cast\<std::size_t>(RequestType::PLAYER_END_REQUESTS)> requests_array:** The requests array holds a slot for each request type that exists, and it is scanned every frame to determine if any actions need to be taken for the player. This includes things like requests to move to a destination or create a new Unit.
* **std::unordered_map\<uint64_t, Request> unit_requests:** Similar to the requests_array, but holds requests for individual Units instead.
* **std::unordered_map\<uint64_t, std::shared_ptr\<Unit>> units:** A map of all Units owned by the Player, accessed by its unique id.
* **sf::Vector2f position:** The position of the player in the game World.
* **std::atomic<int> resources:** The number of resources the Player has.

#### Important methods





### Unit.hpp

Important variables
* **std::stack<Event> events:** Events are actions recorded by the Player, such as an attack, a death, or gathering resources. This is used by the 

## Graphics, Audio, and Input