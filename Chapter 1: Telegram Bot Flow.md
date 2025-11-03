# Chapter 1: Telegram Bot Flow

Imagine you're chatting with a super helpful assistant – that's our bot! When you send it a message or a command, how does it know what to do? How does it understand your request and reply correctly? This is where the concept of "Telegram Bot Flow" comes in. It's like the bot's central brain and communication system.

Let's use a common task as our example: **Adding a new rule to your Shadowrocket configuration** through the bot. This involves a few steps: you tell the bot you want to add a rule, the bot asks for the type of rule, then the actual rule value, and finally, you confirm. The "Telegram Bot Flow" is the system that manages this entire conversation.

## The Bot's Control Room and Receptionists

This "flow" is managed by two main components:

1.  **The Dispatcher**: Think of this as the bot's central control room and reception desk. It's always listening for *all* incoming messages, commands, button clicks, and other interactions from Telegram users. When something arrives, the Dispatcher's job is to figure out which specific "receptionist" should handle it.

2.  **Handlers**: These are like specialized receptionists, each trained to respond to a particular command or type of message. For example, one handler knows how to deal with "add rule" requests, another for "view config," and another for `/start` commands. Once the Dispatcher directs a message to the correct Handler, that Handler takes over the conversation.

But what if a conversation takes multiple steps, like our "add rule" example? That's where **States** come in.

### States: Remembering the Conversation

Imagine our receptionist helping you fill out a form. They need to remember what information they've already collected and what they still need. In bot terms, this "notepad" is called a **State**. When a conversation flows through multiple steps (like asking for rule type, then rule value, then confirmation), the bot uses "states" to keep track of where you are in that specific conversation. This allows the bot to remember context and guide you through multi-step processes.

## How it Works: Adding a Rule (Step-by-Step)

Let's walk through our example of adding a rule:

1.  **You start the process**: You send the message "➕ Добавить правило" to the bot.
2.  **The Dispatcher listens**: The Dispatcher (control room) receives your message. It identifies this specific phrase.
3.  **Dispatcher finds the right Handler**: It knows there's a specific "Add Rule" Handler (`add_rule.py`) designed for this. It passes your message to it.
4.  **The Handler takes over**: The "Add Rule" Handler springs into action.
    *   It tells the bot to remember that you're now in the "choosing rule type" **state**.
    *   It sends you a reply asking, "Выберите тип правила:" along with buttons for different rule types (like "Домен и поддомены", "IP-адрес/диапазон").
5.  **You make a choice**: You click one of the buttons, for example, "Домен и поддомены". This is a "callback query" (a type of message from a button click).
6.  **Dispatcher again**: The Dispatcher receives this callback query. It sends it back to the "Add Rule" Handler (specifically, to a part of the handler that deals with rule type choices).
7.  **Handler updates the state**: The "Add Rule" Handler remembers your choice and updates your conversation to the "entering rule value" **state**. It then asks you to "Введите домен...".
8.  **You provide the value**: You type "google.com" and send it.
9.  **Dispatcher to Handler**: The Dispatcher sends your message to the "Add Rule" Handler. This time, because the conversation is in the "entering rule value" state, the Handler knows this message contains the rule's value.
10. **Handler validates and asks for confirmation**: The Handler checks if "google.com" is a valid domain. If it is, it saves this value and changes the conversation to the "confirming" **state**. It then asks you to confirm, "Добавить правило?" with "✅ Удалить" and "❌ Отменить" buttons.
11. **You confirm**: You click "✅ Удалить".
12. **Dispatcher to Handler (final step)**: The Dispatcher sends this confirmation callback to the "Add Rule" Handler.
13. **Handler finishes the task**: The Handler performs the final action (which involves saving the rule), clears the conversation state (since the task is done), and sends you a final message: "✅ Правило добавлено!".

This entire back-and-forth conversation, guided by the Dispatcher and Handlers using States, is the Telegram Bot Flow in action!

## Visualizing the Flow

Here's a simplified diagram of how the "Add Rule" flow works:

```mermaid
sequenceDiagram
    participant User
    participant Telegram
    participant Dispatcher
    participant AddRule Handler

    User->>Telegram: "➕ Добавить правило"
    Telegram->>Dispatcher: Message Update
    Dispatcher->>AddRule Handler: Process Message (for "➕ Добавить правило")
    AddRule Handler->>Telegram: "Выберите тип правила:" + Buttons
    Telegram->>User: "Выберите тип правила:" + Buttons
    Note over AddRule Handler: Sets state to choosing_type

    User->>Telegram: Click "Домен и поддомены"
    Telegram->>Dispatcher: CallbackQuery Update
    Dispatcher->>AddRule Handler: Process Callback (add:type:DOMAIN-SUFFIX)
    AddRule Handler->>Telegram: "Введите домен:"
    Telegram->>User: "Введите домен:"
    Note over AddRule Handler: Saves type, sets state to entering_value

    User->>Telegram: "google.com"
    Telegram->>Dispatcher: Message Update
    Dispatcher->>AddRule Handler: Process Message (in entering_value state)
    AddRule Handler->>Telegram: "Подтвердите добавление" + Buttons
    Telegram->>User: "Подтвердите добавление" + Buttons
    Note over AddRule Handler: Validates value, saves it, sets state to confirming

    User->>Telegram: Click "✅ Добавить"
    Telegram->>Dispatcher: CallbackQuery Update
    Dispatcher->>AddRule Handler: Process Callback (add:confirm:add in confirming state)
    AddRule Handler->>Telegram: "✅ Правило добавлено"
    Telegram->>User: "✅ Правило добавлено"
    Note over AddRule Handler: Performs final action, clears state
```

## Under the Hood: The Code

Let's look at how these concepts are translated into code.

### The Dispatcher Setup (`bot/main.py`)

The `Dispatcher` is the core of our bot. It's set up in the `bot/main.py` file. This is where we create the "control room" and tell it about all the "receptionists" (Handlers) it needs to manage.

```python
# File: bot/main.py
from aiogram import Bot, Dispatcher
from aiogram.fsm.storage.memory import MemoryStorage
from bot.handlers import start, add_rule, view_config, delete_rule, cancel

async def main() -> None:
    # ... other setup code ...
    bot = Bot(settings.bot_token, default=DefaultBotProperties(parse_mode=ParseMode.HTML))
    dp = Dispatcher(storage=MemoryStorage()) # This is our central control room!

    # Here we tell the Dispatcher about all our "receptionists" (handlers)
    dp.include_routers(
        cancel.router,
        start.router,
        add_rule.router, # This is our "Add Rule" receptionist
        view_config.router,
        delete_rule.router,
    )

    # ... more code to start the bot ...
    await dp.start_polling(bot)
```

In this snippet:
*   `dp = Dispatcher(...)` creates the main control room. We also tell it to use `MemoryStorage()` to remember conversation states.
*   `dp.include_routers(...)` is how we register all our different "receptionists" (collections of Handlers) with the Dispatcher. The `add_rule.router` is the one specifically for managing adding new rules.

### The "Add Rule" Receptionist (`bot/handlers/add_rule.py`)

This file contains the logic for the "Add Rule" Handler. It defines the conversation steps (States) and how to react to different messages at each step.

First, we define the "states" for our multi-step conversation using `StatesGroup` and `State`:

```python
# File: bot/handlers/add_rule.py
from aiogram.fsm.state import StatesGroup, State

# Define the steps for our "Add Rule" conversation
class AddRule(StatesGroup):
    choosing_type = State()  # Step 1: User needs to choose rule type
    entering_value = State() # Step 2: User needs to enter the rule value
    confirming = State()     # Step 3: User needs to confirm the action
```

Next, we define the entry point – the first message that triggers this Handler:

```python
# File: bot/handlers/add_rule.py
from aiogram import Router, F
from aiogram.fsm.context import FSMContext
from aiogram.types import Message
from bot.keyboards.rule_type import rule_type_kb

router = Router() # This is our specific "Add Rule" receptionist's desk

# This handler responds when the Dispatcher sees the text "➕ Добавить правило"
@router.message(F.text == "➕ Добавить правило")
async def add_entrypoint(m: Message, state: FSMContext) -> None:
    await state.clear() # Clear any old conversation state
    await state.set_state(AddRule.choosing_type) # Set the current conversation step
    await m.answer("Выберите тип правила:", reply_markup=rule_type_kb().as_markup())
```

When the Dispatcher sees the message "➕ Добавить правило", it directs it to `add_entrypoint`. This function then sets the conversation state to `AddRule.choosing_type` and sends a message with buttons for rule types (created by `rule_type_kb()`).

After the user clicks a button, a "callback query" is sent. Another part of our "Add Rule" Handler (`on_choose_type`) takes care of this:

```python
# File: bot/handlers/add_rule.py
# ... imports ...
@router.callback_query(F.data.startswith("add:type:"))
async def on_choose_type(c: CallbackQuery, state: FSMContext) -> None:
    _, _, raw_type = c.data.split(":", 2)
    await state.update_data(rule_type=raw_type) # Store the chosen rule type
    await state.set_state(AddRule.entering_value) # Move to the next conversation step
    await c.message.edit_text("Введите домен (например: google.com).") # Ask for the rule value
    await c.answer()
```

This `on_choose_type` function gets the chosen rule type from the button data, saves it using `state.update_data()`, and then sets the conversation to `AddRule.entering_value`, asking the user to provide the actual rule.

Finally, when the user sends the rule value, the `on_enter_value` function handles it. Notice how `@router.message(AddRule.entering_value)` tells the Dispatcher to *only* send messages to this handler if the conversation is currently in the `AddRule.entering_value` state.

```python
# File: bot/handlers/add_rule.py
# ... imports ...
@router.message(AddRule.entering_value) # This handler is only active in this specific state
async def on_enter_value(m: Message, state: FSMContext, store: GitHubFileStore) -> None:
    value_raw = (m.text or "").strip()
    data = await state.get_data() # Retrieve previously stored data (like rule_type)
    raw_type = data.get("rule_type")

    # ... (simplified) validation and processing logic ...
    # if not ok:
    #    await m.answer(f"❌ Ошибка ввода\n\n{error}")
    #    return

    await state.update_data(value=norm_value) # Store the validated rule value
    await state.set_state(AddRule.confirming) # Move to the confirmation step
    await m.answer(
        f"Тип: {raw_type}\nЗначение: {norm_value}\n\nПодтвердите:",
        reply_markup=confirm_add_kb().as_markup() # Show confirmation buttons
    )
```

The `on_enter_value` function retrieves the rule type from `state.get_data()`, processes the user's input, and then moves the conversation to the `AddRule.confirming` state, presenting confirmation buttons.

## Conclusion

You've just learned about the core of how our Telegram bot communicates and interacts! The **Dispatcher** acts as the central control, directing all incoming messages. **Handlers** are the specialized workers that respond to specific commands or user inputs. And **States** help the bot remember where it is in a multi-step conversation, making the interaction smooth and intuitive.

This basic "flow" is crucial for any interactive bot. But what happens if an unauthorized user tries to add or view rules? We need a way to control who can use these commands. That's exactly what we'll cover in the next chapter: [[User Access Control|Chapter 2: User Access Control]].
