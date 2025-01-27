# Conversation Managers
Conversation managers manage the conversations in games. They are responsible for controlling the flow of the conversation.

## Conversation Manager Class
The conversation manager class is a class that manages conversations in games. The conversation manager class has the following methods and properties:

- `__init__(self,config, initialize=True)`: Initializes the conversation manager. The `config` parameter is the config of the conversation manager. The `initialize` parameter is a boolean that determines if the conversation manager should be initialized.
- `setup_character(self, character_info)`: Sets up the character that the player has selected.
- `update_game_state(self)`: Updates the game state of the character.
- `new_message(self, msg)`: Adds a new message to the conversation.
- `has_message(self, message)`: Checks if the conversation has a message.
- `get_conversation_type(self)`: Returns the type of conversation as a string - none, single_npc_with_npc, single_player_with_npc, multi_npc.
- `pre_initialization(self)`: Pre-initializes the conversation manager.
- `post_initialization(self)`: Post-initializes the conversation manager.
- `get_context(self)`: Returns the current context(in the form of a list of messages) for the given active characters in the ongoing conversation.
- `get_loggable_context(self)`: Returns the current context(in the form of a list of messages) for the given active characters in the ongoing conversation.
- `get_response(self, force_speaker=None)`: Get response from LLM and NPC(s) in the conversation.
- `await_and_setup_conversation(self)`: Wait for the conversation to begin and setup the conversation.
- `step(self)`: Step through the conversation.
- `reload_conversation(self)`: Reload the conversation - Used when the conversation has ended or the conversation limit has been reached.

## Method Details
### `__init__(self,config, initialize=True)` Method
Initializes the conversation manager. The `config` parameter is the config of the conversation manager. The `initialize` parameter is a boolean that determines if the conversation manager should be initialized.

### `setup_character(self, character_info)` Method
Sets up the character that the player has selected. The adds the character info loaded from the [character database](/CharacterDatabase.md) to the [characters manager](/CharactersManager.md), which instantiates the character manager and sets the active character. Then the character manager is returned.

### `update_game_state(self)` Method
Updates the game state of the character. This method is called at each step of the conversation to update the game state of the character.

### `new_message(self, msg)` Method
Adds a new message to the conversation. The message is added to the conversation history and the character's memory manager.

### `has_message(self, message)` Method
Checks if the conversation has a message. This method checks if the conversation has a message by comparing the message ID, role, and content.

### `get_conversation_type(self)` Method
Returns the type of conversation as a string - none, single_npc_with_npc, single_player_with_npc, multi_npc. This method returns the type of conversation based on the number of active characters in the conversation.

### `pre_initialization(self)` Method
Pre-initializes the conversation manager. This method is called before the conversation manager is initialized. It creates the LLM and Tokenizer based on the config.

### `post_initialization(self)` Method
Post-initializes the conversation manager. This method is called after the conversation manager is initialized. It creates the Thought Process Manager, Character Manager, Game Interface, and Behavior Manager based on the config.

### `get_context(self)` Method
Returns the current context(in the form of a list of messages) for the given active characters in the ongoing conversation. This method returns the current context of the conversation based on the active characters.

### `get_loggable_context(self)` Method
Returns the current context(in the form of a list of messages) for the given active characters in the ongoing conversation. This method returns the current context of the conversation in a loggable format.

### `get_response(self, force_speaker=None)` Method
Get response from LLM and NPC(s) in the conversation. This method gets the response from the LLM and NPC(s) in the conversation based on the force speaker.

### `await_and_setup_conversation(self)` Method
Wait for the conversation to begin and setup the conversation. This method waits for the conversation to begin and sets up the conversation when outside of the conversation.

### `step(self)` Method
Step through the conversation. This method processes player input and NPC response until the conversation ends at each step of the conversation.

### `reload_conversation(self)` Method
Reload the conversation - Used when the conversation has ended or the conversation limit has been reached. This method reloads the conversation when the conversation has ended or the conversation limit has been reached.

## Inheriting from the Base Conversation Class
When creating a new conversation manager, you should inherit from the base conversation class. This ensures that the conversation manager has access to the base conversation class's methods and properties. To inherit from the base conversation class, you should create a new Python file in the `./src/conversation_managers/` directory and import the base conversation class. You should then create a new class that inherits from the base conversation class and implement any additional methods or properties that are required for your conversation manager.

```python
print("Loading custom_conversation_manager.py")
from src.logging import logging
import src.conversation_managers.base_conversation_manager as base_conversation_manager
logging.info("Imported required libraries in custom_conversation_manager.py")

valid_games = ["custom"]
manager_slug = "custom"

class ConversationManager(base_conversation_manager.BaseConversationManager):
    def __init__(self, config, initialize=True):
        super().__init__(config, initialize)
        print("Loading Custom Conversation Manager")
        logging.info(f"Custom Conversation Manager Initialized")
        if initialize:
            self.game_interface.write_game_info('_pantella_status', 'Started Pantella')
        
    def await_and_setup_conversation(self):
        logging.info('Custom Conversation Manager: await_and_setup_conversation()')
        # Your custom code here

    def step(self):
        logging.info('Custom Conversation Manager: step()')
        # Your custom code here
```