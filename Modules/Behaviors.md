# Behaviors
In Pantella, behaviors are the actions that are triggered by the characters in the game. They are responsible for controlling the behaviors of the characters in games by allowing the LLM to trigger behaviors that create game events, or trigger in game scripts. Behaviors can be added in [addons](./Addons.md), the ones in the main directory are the default behaviors that should always be present.

## Base Behavior Class
The base behavior class is the class that all behaviors should inherit from. It contains the following properties and methods:

- `__init__(self, manager)`: Initializes the behavior. The `manager` parameter is the behavior manager that the behavior is associated with.
- `conversation_manager`: Returns the conversation manager that the behavior is associated with.
- `character_manager`: Returns the character manager that the behavior is associated with.
- `prompt_style`: Returns the prompt style that the behavior is associated with.
- `behavior_style`: Returns the behavior style that the behavior is associated with.
- `_run(self, run=False, speaker_character=None, sentence=None)`: Runs the behavior. The `run` parameter is a boolean that determines if the behavior should run. The `speaker_character` parameter is the character that is speaking. The `sentence` parameter is the sentence that is being evaluated. The method returns the keyword of the behavior.
- `run(self, speaker_character=None, sentence=None)`: Runs the behavior. The `speaker_character` parameter is the character that is speaking. The `sentence` parameter is the sentence that is being evaluated.
- `player_run(self, sentence=None)`: Runs the behavior for the player. The `sentence` parameter is the sentence that is being evaluated.
- `valid(self)`: Determines if the behavior is valid. The method returns a boolean that determines if the behavior is valid.
- `queue_actor_method(self, speaker_character, method_name, *args)`: Queues a method to be run on the actor in game via the game interface. The `speaker_character` parameter is the character that is speaking. The `method_name` parameter is the name of the method that is being run. The `*args` parameter is the arguments that are passed to the method.
- `new_game_event(self, game_event_string)`: Creates a new game event. The `game_event_string` parameter is the string that is being created.

## Method Details
### `__init__(self,conversation_manager)` Method
Initializes the behavior. It loads the default behaviors and the addon behaviors. When creating a new behavior, you should call the parent class's `__init__` method to ensure that the default behaviors are loaded. The `conversation_manager` parameter is the conversation manager that the behavior is associated with. When creating a new behavior, you should call the parent class's `__init__` method to ensure that the default behaviors are loaded and that the behavior has access to the default behavior manager's methods. You should then set the properties of the behavior, such as the keyword, description, examples, and valid games.

### `conversation_manager` Property
Returns the conversation manager that's currently running.

### `character_manager` Property
Returns the character manager that's currently running.

### `prompt_style` Property
Returns the currently set prompt style.

### `behavior_style` Property
Returns the currently set behavior style.

### `_run(self, run=False, speaker_character=None, sentence=None)` Method
Runs the behavior. The `run` parameter is a boolean that determines if the behavior should run. The `speaker_character` parameter is the character that is speaking. The `sentence` parameter is the sentence that is being evaluated. The method returns the keyword of the behavior. This is a private method and should not be called or typically edited directly when implementing a new behavior.

### `run(self, speaker_character=None, sentence=None)` Method
Runs the behavior. The `speaker_character` parameter is the character that is speaking. The `sentence` parameter is the sentence that is being evaluated. This method can be overwritten by the child class.

### `player_run(self, sentence=None)` Method
Runs the behavior when the player speaks based on what the player said. The `sentence` parameter is the sentence that is being evaluated. This method can be overwritten by the child class.

### `valid(self)` Method
Determines if the behavior is valid. The method returns a boolean that determines if the behavior is valid. This method shouldn't be overwritten by the child class.

### `queue_actor_method(self, speaker_character, method_name, *args)` Method
Queues a method to be run on the actor in game via the game interface. The `speaker_character` parameter is the character that is speaking. The `method_name` parameter is the name of the method that is being run. The `*args` parameter is the arguments that are passed to the method. This method can be used to queue an arbitrary method to be run on the actor in game via the game interface.

### `new_game_event(self, game_event_string)` Method
Creates a new game event. The `game_event_string` parameter is the string that is being created. This method can be used to create a new game event. This method shouldn't be overwritten by the child class typically unless making a new base behavior. Example usage of this method is to create a new base behavior to support a new game_interface.

## Example of a Behavior

This is an example of how you might add a basic behavior to Pantella. This behavior is triggered by the player saying "I want to trigger the custom behavior." The behavior logs that the player is triggering the custom behavior and creates a new game event with the message that the player is triggering the custom behavior.

```python
from src.logging import logging
import src.behaviors.base_behavior as base_behavior

class Behavior(base_behavior.BaseBehavior):
    def __init__(self, manager):
        super().__init__(manager)
        self.keyword = "CustomBehavior"
        self.description = "This is a custom behavior that can be triggered."
        self.examples = [
            [
                {
                    "role": "user",
                    "name": "Player",
                    "content":"I want to trigger the custom behavior."
                },
                {
                    "role": "assistant",
                    "content":"{command} This is a custom behavior that can be triggered."
                },
            ]
        ]
        self.valid_games = ["skyrim","skyrimvr"]

    def run(self, speaker_character=None, sentence=None):
        logging.info(f"{speaker_character.name} is triggering the custom behavior.")
        self.new_game_event(f"{speaker_character.name} is triggering the custom behavior.")
```
