# Chapter 2: User Access Control

In [Chapter 1: Telegram Bot Flow](Chapter 1: Telegram Bot Flow.md), we learned how our bot acts like a super helpful assistant, managing conversations and understanding your commands to, say, add a new rule. But what if just anyone could talk to your bot and change your Shadowrocket configuration? That wouldn't be very secure, would it?

Imagine you have a private club, and you don't want just anyone walking in. You need a "bouncer" at the door. In the world of our bot, this "bouncer" is what we call **User Access Control**. It's a critical security feature that makes sure only authorized people can use your bot's powerful features.

## The Problem: Unauthorized Access

Our bot can do important things like [adding new rules](05_rule_management_logic_.md) or [deleting existing ones](05_rule_management_logic_.md) in your Shadowrocket configuration. If someone accidentally (or maliciously) gets hold of your bot's public link and starts sending commands, they could mess up your rules or access sensitive information. We need a way to say, "Hold on, who are you? Are you on the guest list?"

## The Solution: The `AccessMiddleware` Bouncer

This is where `AccessMiddleware` comes in. Think of it as the bot's vigilant bouncer. Every single message or command that comes into the bot first has to pass through this middleware. Its job is simple: check the user's Telegram ID against a special list of `allowed_users`.

*   **If you're on the list**: Welcome! Your request goes through to the [Dispatcher](Chapter 1: Telegram Bot Flow.md) and then to the correct [Handler](Chapter 1: Telegram Bot Flow.md).
*   **If you're NOT on the list**: Access denied! The middleware politely blocks your request, sends an "Access denied" message, and prevents you from doing anything with the bot.

This ensures that only *you* (or whoever you explicitly authorize) can make changes or view information through the bot.

## How to Set Up Your Guest List (`allowed_users`)

The `AccessMiddleware` needs to know who's allowed. This "guest list" is provided through your bot's [Application Settings](Chapter 3: Application Settings.md), specifically a setting called `ALLOWED_USERS`.

### 1. Find Your Telegram User ID

First, you need to know your own unique Telegram User ID (a number). Here's how you can usually find it:

*   **Using a bot**: Search for bots like `@userinfobot` or `@RawDataBot` on Telegram. Send them any message, and they will reply with information, including your `id` (e.g., `123456789`).
*   **In your bot's logs (if you've already tried to use it)**: If your bot is running, and you send it a message, its logs might show your user ID when it tries to process your request (before it's denied by the middleware).

### 2. Add Your ID to the `.env` File

Once you have your Telegram User ID (let's say it's `123456789`), you'll add it to your bot's `.env` file. This file stores your bot's important settings.

Open your `.env` file (or create it in the same directory as your `main.py` if it doesn't exist) and add this line:

```dotenv
ALLOWED_USERS=123456789
```

If you have multiple people who should be allowed, you can separate their IDs with commas:

```dotenv
ALLOWED_USERS=123456789,987654321
```

> **Important**: If `ALLOWED_USERS` is left empty or not set, the bot will warn you in the logs and *allow everyone* to use it. Make sure to always set it for security!

## How It Works: The Bouncer in Action

Let's visualize how the `AccessMiddleware` steps in:

```mermaid
sequenceDiagram
    participant User
    participant Telegram
    participant Dispatcher
    participant AccessMiddleware
    participant AddRule Handler

    User->>Telegram: "➕ Добавить правило" (Message)
    Telegram->>Dispatcher: Message Update
    Dispatcher->>AccessMiddleware: Intercept Message
    Note over AccessMiddleware: Checks user's ID against ALLOWED_USERS
    alt User is Allowed
        AccessMiddleware->>AddRule Handler: Pass Message
        Note over AddRule Handler: Continues bot flow (Chapter 1)
        AddRule Handler->>Telegram: "Выберите тип правила:"
        Telegram->>User: "Выберите тип правила:"
    else User is NOT Allowed
        AccessMiddleware->>Telegram: "Доступ ограничен."
        Telegram->>User: "Доступ ограничен."
        Note over AccessMiddleware: Stops processing; handler not called
    end
```

As you can see, the `AccessMiddleware` gets the first look at any interaction. Only if it grants access does the message move on to the specific [Handlers](Chapter 1: Telegram Bot Flow.md) that deal with commands like "Add Rule".

## Under the Hood: The Code

Let's peek at how this "bouncer" is implemented in the project.

### 1. Defining the Guest List Setting (`bot/config.py`)

First, we need a way for our bot to read the `ALLOWED_USERS` setting from your `.env` file. This is handled in the `bot/config.py` file, which defines all our application settings.

```python
# File: bot/config.py
from typing import List
from pydantic import Field # Used to describe our settings
from pydantic_settings import BaseSettings, SettingsConfigDict # Helps load settings

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env") # Load settings from .env

    # This is the list of Telegram user IDs allowed to use the bot.
    # It reads from a variable named ALLOWED_USERS in your .env file.
    allowed_users: List[int] = Field(default_factory=list, alias="ALLOWED_USERS")

    # There's also some smart code (a "validator") here that ensures
    # if you put "123, 456" in your .env, it turns it into a proper list [123, 456].
```
This code snippet shows that our `Settings` class has an `allowed_users` field, which is a list of numbers. It automatically reads this from your `.env` file using the `ALLOWED_USERS` variable.

### 2. The Bouncer's Logic (`bot/middlewares/access.py`)

This file contains the actual `AccessMiddleware` code.

```python
# File: bot/middlewares/access.py
# ... imports ...
from aiogram import BaseMiddleware
from aiogram.types import TelegramObject, Message, CallbackQuery

class AccessMiddleware(BaseMiddleware):
    def __init__(self, allowed_users: list[int] | None = None) -> None:
        super().__init__()
        # This is the secret list of "VIPs" allowed to use the bot
        self.allowed = set(allowed_users or [])
        # We even warn you if the VIP list is empty, because that means anyone can use the bot!
        # logger.warning("⚠️ ALLOWED_USERS is empty...")

    async def __call__( # This method runs for every incoming message/button click
        self, handler: Callable[[TelegramObject, dict[str, Any]], Awaitable[Any]], event: TelegramObject, data: dict[str, Any]
    ) -> Any:
        # If there's no VIP list, everyone's a VIP! (This means it's less secure)
        if not self.allowed:
            return await handler(event, data) # Pass the message to the next stage

        user_id = None
        # We figure out who sent the message or clicked the button
        if isinstance(event, Message):
            user_id = event.from_user.id
        elif isinstance(event, CallbackQuery):
            user_id = event.from_user.id
        
        # Is this user on our VIP list?
        if user_id and user_id in self.allowed:
            return await handler(event, data) # Yes! Let them proceed to the next step.
        
        # No! Send them a "Sorry, access denied" message and stop here.
        if isinstance(event, Message):
            await event.answer("Доступ ограничен. Обратитесь к администратору.")
        # If it was a button click, we'd also send an alert.
        return # Important: We stop processing the event here.
```
In this code:
*   The `__init__` method receives the `allowed_users` list (our guest list) when the middleware is created.
*   The `__call__` method is the core of the bouncer. It runs every time a message or button click comes in.
*   It tries to get the `user_id` from the incoming `event` (which could be a `Message` or a `CallbackQuery`).
*   Then, it checks `if user_id in self.allowed`.
    *   If the user is allowed, `return await handler(event, data)` means it lets the message pass through to the regular bot [Handlers](Chapter 1: Telegram Bot Flow.md).
    *   If the user is *not* allowed, it sends an "Access denied" message and then `return` (without calling `handler`), effectively blocking the request.

### 3. Registering the Bouncer (`bot/main.py`)

Finally, we need to tell our bot's central control room (the [Dispatcher](Chapter 1: Telegram Bot Flow.md)) to actually *use* our `AccessMiddleware`. This happens in `bot/main.py` where the bot is set up.

```python
# File: bot/main.py
import asyncio
# ... other imports ...
from bot.config import get_settings # To get our ALLOWED_USERS setting
from bot.middlewares.access import AccessMiddleware # Our "bouncer" code
# ... other imports ...

async def main() -> None:
    settings = get_settings() # Load all our bot settings (including ALLOWED_USERS)

    # ... bot and dispatcher setup ...

    # We register our "bouncer" here!
    # It will check every incoming message...
    dp.message.middleware(AccessMiddleware(settings.allowed_users))
    # ...and every incoming button click.
    dp.callback_query.middleware(AccessMiddleware(settings.allowed_users))

    # ... include routers (handlers) and start bot ...
```
Here, `dp.message.middleware(...)` and `dp.callback_query.middleware(...)` are the lines that tell the [Dispatcher](Chapter 1: Telegram Bot Flow.md) to apply our `AccessMiddleware` to all incoming messages and button clicks. We pass it the `settings.allowed_users` list so it knows who's on the guest list.

## Conclusion

User Access Control is like having a reliable security guard for your bot. By using the `AccessMiddleware` and the `ALLOWED_USERS` setting, you ensure that only authorized individuals can interact with your bot and manage your Shadowrocket configuration. This is a fundamental layer of security for any bot that handles sensitive operations.

Now that we've secured our bot, let's dive deeper into how all these crucial settings (like `ALLOWED_USERS`, GitHub tokens, etc.) are managed and loaded by our application in the next chapter: [Application Settings](Chapter 3: Application Settings.md).
