# Chapter 3: Application Settings

In [Chapter 2: User Access Control](Chapter 2: User Access Control.md), we learned how important it is to secure our bot by only allowing authorized users to interact with it. We even saw a setting called `ALLOWED_USERS` in action. But where do these settings come from? How does the bot know what your Telegram token is, or which GitHub repository to save rules to?

Imagine your bot is a smart appliance, like a fancy coffee maker. To make the perfect coffee, it needs instructions: "Use these beans," "brew at this temperature," "serve in this cup." Our bot is similar; it needs its own set of instructions to function correctly. This is where **Application Settings** come in.

Think of Application Settings as the bot's configuration panel or its personalized instruction manual. It's how we tell the bot all the crucial information it needs to operate, such as:

*   **Its Identity**: What's its Telegram bot token?
*   **Where to Store Data**: What's your GitHub access token, and which repository, file path, and branch should it use for your Shadowrocket rules?
*   **Who Can Use It**: Which Telegram users are allowed to send commands (our `ALLOWED_USERS` from the last chapter)?
*   **How to Log**: How detailed should its internal messages be, and in what format?

These settings are fundamental for customizability and security, ensuring the bot knows who it is, where to find its data, and who its authorized users are.

## The Problem: Hardcoding vs. Flexibility

If we wrote these values directly into the bot's code, it would be a mess!
*   **Security Risk**: Sensitive information like tokens would be visible to anyone looking at the code.
*   **Lack of Flexibility**: Every time we wanted to change a setting (like the GitHub repository), we'd have to edit the code and redeploy the entire bot. This is not practical.

## The Solution: External Configuration with `.env`

Our bot solves this by reading its settings from outside the code, specifically from **environment variables** or a special file called `.env`. This keeps sensitive information secure and allows you to easily customize the bot without touching its core logic.

### How to Use: Setting Up Your Bot's Instructions

All of your bot's essential instructions are stored in a file named `.env` in the same folder where you run your bot.

1.  **Create your `.env` file**: If you followed the [Quick Start](https://github.com/toffguy77/shadowrocker_config-tg_updater/blob/main/README.md#quick-start), you would have used `make env` to create it. It usually looks like this:

    ```dotenv
    BOT_TOKEN=
    GITHUB_TOKEN=
    GITHUB_OWNER=
    GITHUB_REPO=
    GITHUB_PATH=
    GITHUB_BRANCH=
    ALLOWED_USERS=
    LOG_LEVEL=INFO
    LOG_JSON=True
    METRICS_ADDR=0.0.0.0:9123
    ```

2.  **Fill in the blanks**: You need to provide actual values for these settings. Here are the most important ones:

    *   `BOT_TOKEN`: This is the unique token your Telegram bot gets from BotFather. It's like your bot's password to connect to Telegram.
    *   `GITHUB_TOKEN`: A personal access token from GitHub that allows your bot to read and write to your repository.
    *   `GITHUB_OWNER`, `GITHUB_REPO`, `GITHUB_PATH`, `GITHUB_BRANCH`: These tell the bot *exactly* where your Shadowrocket rules file is located on GitHub.
        *   `GITHUB_OWNER`: Your GitHub username (or the organization's name).
        *   `GITHUB_REPO`: The name of the repository (e.g., `shadowrocket-configuration-file`).
        *   `GITHUB_PATH`: The full path to your rules file *inside* the repository (e.g., `rules/private.list`).
        *   `GITHUB_BRANCH`: The branch where your rules file resides (usually `main`).
    *   `ALLOWED_USERS`: Your Telegram user ID(s) (comma-separated if more than one), as we discussed in [Chapter 2: User Access Control](Chapter 2: User Access Control.md).

    **Example `.env` (filled out):**

    ```dotenv
    BOT_TOKEN=1234567890:ABCDEFGHIJKLMN_OPQRSTUVWXYZ-abcdefghijklmno
    GITHUB_TOKEN=ghp_THISISMYVERYSECRETGITHUBTOKENXYZ123ABC
    GITHUB_OWNER=your_github_username
    GITHUB_REPO=my-shadowrocket-rules
    GITHUB_PATH=configurations/my_rules.txt
    GITHUB_BRANCH=main
    ALLOWED_USERS=123456789,987654321
    LOG_LEVEL=INFO
    LOG_JSON=True
    METRICS_ADDR=0.0.0.0:9123
    ```

    With this `.env` file, when the bot starts, it will automatically read these values and know all the necessary instructions to operate.

## Under the Hood: How the Bot Reads Its Instructions

So, how does the bot actually *read* these variables from the `.env` file or from the system's environment? It uses a clever "Settings Manager" system.

### The Settings Manager at Work

1.  **Bot Startup**: When you start the bot (e.g., `make run`), the very first thing it does is try to gather its instructions.
2.  **Consulting the Environment**: It looks for special "environment variables" that might have been set directly in your operating system.
3.  **Checking the `.env` file**: If it doesn't find a variable there, it then looks for the same variable in your `.env` file.
4.  **Building the Instruction Manual**: Once it has collected all the values, it organizes them into a single, easy-to-use "Settings object" that the rest of the bot's code can use.

Here's a simplified visual of this process:

```mermaid
sequenceDiagram
    participant Your_Computer
    participant Bot_Startup
    participant Settings_Manager
    participant Env_Vars_or_DotEnv_File
    participant Settings_Object

    Your_Computer->>Bot_Startup: Start Bot (e.g., 'make run')
    Bot_Startup->>Settings_Manager: "Hey, I need instructions!"
    Settings_Manager->>Env_Vars_or_DotEnv_File: Look for BOT_TOKEN, GITHUB_OWNER, etc.
    Env_Vars_or_DotEnv_File->>Settings_Manager: Provide values (e.g., "123...")
    Settings_Manager->>Settings_Object: Create complete 'Settings' (instruction manual)
    Settings_Object->>Bot_Startup: "Here are all your instructions!"
    Note over Bot_Startup: Now the bot knows what to do!
```

### The Code: Defining and Loading Settings (`bot/config.py`)

The heart of our Settings Manager is defined in the `bot/config.py` file. This is where we tell the bot *what* settings to expect and *how* to load them.

```python
# File: bot/config.py
from functools import lru_cache
from typing import List
from pydantic import Field, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict

# This class defines all the settings our bot needs
class Settings(BaseSettings):
    # This tells our settings manager to look for a '.env' file
    model_config = SettingsConfigDict(env_file=".env", case_sensitive=False)

    # These are our individual settings, with their names and default values
    bot_token: str = Field(alias="BOT_TOKEN") # Maps to BOT_TOKEN in .env
    github_token: str = Field(alias="GITHUB_TOKEN") # Maps to GITHUB_TOKEN
    github_owner: str = Field(default="toffguy77", alias="GITHUB_OWNER")
    github_repo: str = Field(default="shadowrocket-configuration-file", alias="GITHUB_REPO")
    github_path: str = Field(default="rules/private.list", alias="GITHUB_PATH")
    github_branch: str = Field(default="main", alias="GITHUB_BRANCH")
    allowed_users: List[int] = Field(default_factory=list, alias="ALLOWED_USERS") # List of numbers

    # ... other settings like logging and metrics ...

    # This special function helps convert a comma-separated string
    # (like "123,456") from .env into a proper list of numbers for allowed_users.
    @field_validator("allowed_users", mode="before")
    @classmethod
    def _parse_allowed_users(cls, v):
        # ... logic to parse string into list of ints ...
        return [] # Simplified: In reality, it parses the string.

# This function creates and provides the settings object.
# @lru_cache ensures settings are loaded only once, for efficiency.
@lru_cache
def get_settings() -> Settings:
    return Settings()
```

In this code:
*   The `Settings` class (thanks to `pydantic_settings.BaseSettings`) automatically knows how to load values from environment variables and `.env`.
*   `model_config = SettingsConfigDict(env_file=".env")` explicitly tells it to look in the `.env` file.
*   Each variable like `bot_token: str = Field(alias="BOT_TOKEN")` tells the system: "Expect a string value for `bot_token`, and look for it under the name `BOT_TOKEN` in the environment or `.env`."
*   The `@field_validator` for `allowed_users` is a smart piece of code that takes a comma-separated string (e.g., `"123,456"`) from your `.env` and turns it into a proper list of numbers `[123, 456]` for the bot's use.
*   `@lru_cache` on `get_settings()` is important: it ensures that the settings are loaded *only once* when the bot starts up, even if different parts of the code ask for settings multiple times. This makes the bot more efficient.

### Using the Settings in the Bot's Main File (`bot/main.py`)

Finally, the bot's main entry point, `bot/main.py`, uses the `get_settings()` function to retrieve all these crucial instructions:

```python
# File: bot/main.py
import asyncio
from aiogram import Bot, Dispatcher
from aiogram.enums import ParseMode
from aiogram.client.default import DefaultBotProperties
from bot.config import get_settings # Our function to load settings
from bot.middlewares.access import AccessMiddleware # Our "bouncer" from Chapter 2

async def main() -> None:
    # Get all the bot's instructions!
    settings = get_settings()

    # Create the Telegram Bot object using the token from settings
    bot = Bot(settings.bot_token, default=DefaultBotProperties(parse_mode=ParseMode.HTML))
    dp = Dispatcher() # The Dispatcher (control room)

    # Apply our AccessMiddleware (bouncer) using the allowed_users list from settings
    dp.message.middleware(AccessMiddleware(settings.allowed_users))
    dp.callback_query.middleware(AccessMiddleware(settings.allowed_users))

    # ... include other handlers ...

    # Start the bot
    await dp.start_polling(bot)

# This is where the bot actually starts running
if __name__ == "__main__":
    asyncio.run(main())
```

Here, `settings = get_settings()` loads all the configurations. Then, `bot = Bot(settings.bot_token, ...)` uses the `bot_token` to initialize the Telegram bot. And `AccessMiddleware(settings.allowed_users)` uses the list of allowed users to set up our access control. This demonstrates how easily the bot can access all its crucial "instructions" once they are loaded.

## Conclusion

Application Settings are the brain of our bot, providing all the essential instructions it needs to operate securely and flexibly. By using `.env` files and a robust Settings Manager, we can keep sensitive information safe and easily customize the bot without changing its code. This makes our bot easy to deploy and maintain.

Now that our bot knows who it is and who can talk to it, how does it actually *store* and *retrieve* those Shadowrocket rules? That's what we'll explore in the next chapter: [GitHub File Storage](Chapter 4: GitHub File Storage.md).
