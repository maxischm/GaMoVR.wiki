# Game and Project Structure

The project consists of three major parts, the game's lobby, the Hangman-related contents, and the multi-viewpoint modelling environment.

## Start Screen and Game Lobby

When starting the game, the player starts in the scene called `StartScreen`. There, they can change their username used in the gamification engine to create the player profile.

After the start screen, the player enters the `UmlLearningLobby`. In the learning lobby, there is the game-selection panel where players can select the game they want to play, unlock new UML elements etc. Additionally, in the lobby, there is a robot assistant. It explains at the beginning of the game the different screens and how the player can interact with them.

## Hangman Games

For the Hangman games, there are four different scenes in total.

* `HangmanClassicTutorial` (specific scene for introducing the player to the game mechanics and in-game controls)
* `HangmanClassic` (used for playing normal Hangman levels)
* `HangmanAgainstTheClock` (used for playing Hangman levels containing a timer for the loss condition)
* `HangmanTestMode` (used for playing Hangman levels in which the player has to find mistakes in a given model)

The specific modelling levels are defined in `Assets/ConfigurationFiles/HangmanLevels/UmlHangmanLevels.asset`. This scriptable object contains lists for each of the game modes containing individual level definitions. A level definition contains the following components:

* Level Name: Name of the level displayed in the level selection for the player.
* Level ID: Unique ID identifying the level.
* Level Description: Textual description of the game and model. This description is provided to the player during the game to solve the task with.
* XML Model String: XML representation of the UML class diagram the player should create, following the structure shown below.
* Game Mode: `Classic`/`Against The Clock`/`Test Mode` depending on the level. Must match with the list in which the level definition is created.
* Required Model Elements: List of UML element IDs that the player has to have unlocked to be able to play the level.
* XP Reward: Amount of XP awarded to the player after successfully finishing the level.
* Initial Lives/Time: Number of lives the player has in levels where lives are used as loss condition (`Classic` & `Test Mode`) or time to solve the task (in seconds) in timer-based levels (`Against The Clock`).

The UML diagrams are defined by a custom XML format created specifically for this project to make instantiation and definition as modular as possible while trying to keep it as simple as possible.

```xml
<Model>
    <Classes>
        <Class 
            classname="Name"                            // Name of the class
            xPosition="0"                               // x-coordinate to place the class in the level at
            yPosition="1"                               // y-coordinate to place the class in the level at
            zPosition="0"                               // z-coordinate to place the class in the level at
        >
            <Property 
                propertyName="Property1"                // Name of the class's property
                isCreated=["true"/"false"]              // Whether the property should be added to the class upon level initialization
            ></Property>
            ...
            <Method 
                methodName="Method1()"                  // Name of the class's method
                isCreated=["true"/"false"]              // Whether the method should be added to the class upon level initialization
            ></Method>
            ...
        </Class>
        ...
    </Classes>
    ...
    <Connectors>
        <Composition                                   // To create other connectors use "DirectedAssociation"/"Inheritance"/"Aggregation"
            origin="ClassName1"                        // Name of the class to attach to the origin side of the connector
            target="ClassName2"                        // Name of the class to attach to the target side of the connector
            description="connection description text"  // String displayed over the connection in the game
            isCreated=["true"/"false"]                 // Whether this connection should be attached to the classes upon level initialization
            isCorrect=["true"/"false"]                 // Whether this connection is correct in the model (used in Test Mode)
            originAttachXPosition="4.5"                // required only when the connection should be attached upon level initialization
            originAttachYPosition="1"                  // required only when the connection should be attached upon level initialization
            originAttachZPosition="0"                  // required only when the connection should be attached upon level initialization
            targetAttachXPosition="1"                  // required only when the connection should be attached upon level initialization
            targetAttachYPosition="1.5"                // required only when the connection should be attached upon level initialization
            targetAttachZPosition="-2"                 // required only when the connection should be attached upon level initialization
        ></Composition>
        ...
    </Connectors>
</Model>
```

In the Against The Clock Mode and in the Test Mode, the player can use weapons to interact with the environment. The pistols for shooting objects (targets to earn more time in the Against The Clock Mode, classes to remove them from the model in the Test Mode) are accessible by placing either hand next to the hips (a blue sphere should appear) and pressing and holding the `Grab` button. The sword for cutting connections in the Test Mode is accessible by placing either hand behind the head and pressing and holding the `Grab` button.

## Multi-Viewpoint Modelling Environment

The multi-viewpoint modelling environment allows the player to explore the relationship between a UML class diagram describing a basic spaceship and a 3D model of the same spaceship. The 3D model, therein, is basically a real-world representation of a UML object diagram.

The player can interact with both views on the spaceship with the other view being synchronized according to the player's actions.

Right now, the example model only consists of four classes, `ShipBody`, `Wing`, `Thruster`, and `Cannon` which the player can connect via undirected associations to attach the 3D models of the parts, thereby constructing a spaceship model.

The player is given the same set of weapons as in the Test Mode to remove parts of the model in the same was as in the Test Mode. The player can also shoot the 3D objects to destroy them.