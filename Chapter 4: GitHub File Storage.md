# Chapter 4: GitHub File Storage

In [Chapter 3: Application Settings](Chapter 3: Application Settings.md), we learned how our bot gets all its essential instructions, like its Telegram token and, crucially, all the details about your GitHub repository: the owner, the repository name, the specific path to your Shadowrocket rules file, and the branch. But knowing *where* the file is doesn't mean the bot can magically interact with it.

Imagine you have a special notebook where you write down all your Shadowrocket rules. This notebook isn't just lying on your desk; it's securely stored in a digital vault on GitHub. How does our bot, a digital assistant, actually *open* that vault, *read* the current rules, *add* a new rule, and then *save* the updated notebook back into the vault?

This is the job of **GitHub File Storage**. It's the bot's dedicated "librarian" for your Shadowrocket rule file. This "librarian" knows exactly how to talk to GitHub's services, making sure your rules are safely fetched and committed. It's the essential bridge between our friendly Telegram bot and your rules stored online.

## The Problem: Talking to GitHub

GitHub is a powerful platform, but interacting with it programmatically isn't as simple as opening a file on your computer. You can't just `copy` and `paste` to a GitHub repository from a bot!
*   **Web Requests**: You need to send special messages (called API requests) over the internet.
*   **Authentication**: GitHub needs to know who you are and that you have permission.
*   **Data Format**: Files are stored and retrieved in specific ways (like being encoded in Base64).
*   **Reliability**: What if the internet connection is flaky, or GitHub is temporarily busy?

If our bot's "brain" ([Telegram Bot Flow](Chapter 1: Telegram Bot Flow.md)) had to worry about all these technical details every time it wanted to add a rule, it would get very complicated!

## The Solution: The `GitHubFileStore` Librarian

To solve this, we have a specialized component called `GitHubFileStore`. Think of `GitHubFileStore` as our expert librarian. You tell the librarian, "Hey, I need the Shadowrocket rules file," or "Please save these new rules," and the librarian handles *all* the complex interactions with GitHub without you needing to know the technical jargon.

The `GitHubFileStore` focuses on two main tasks:

1.  **`fetch`**: This is like asking the librarian to **retrieve** the latest version of your Shadowrocket rules file from GitHub. It brings the "book" to the bot.
2.  **`commit`**: This is like asking the librarian to **save** a modified version of your rules file back to GitHub. It takes the updated "book" and puts it back in the vault.

This separation means the rest of our bot's code (like the [[Rule Management Logic|Chapter 5: Rule Management Logic]]) doesn't need to worry about *how* to talk to GitHub; it just asks the `GitHubFileStore` to do it.

## How it Works: A Bot's Example

Let's revisit our core use case: **Adding a new rule to your Shadowrocket configuration** through the bot.
When you, an authorized user ([User Access Control](Chapter 2: User Access Control.md)), use the bot to add a rule:

1.  The bot's [Handlers](Chapter 1: Telegram Bot Flow.md) will decide it's time to modify the rules file.
2.  It will ask the `GitHubFileStore` to `fetch` the current rules.
3.  Once it has the current rules, the [[Rule Management Logic|Chapter 5: Rule Management Logic]] will add your new rule to the text.
4.  Finally, it will ask the `GitHubFileStore` to `commit` the updated text back to GitHub.

### Using the Librarian (Simplified Code Example)

You typically won't directly write this code yourself, but it's what happens behind the scenes in our bot's handlers.

First, the bot needs to get an instance of our `GitHubFileStore` librarian. This librarian needs to know all the GitHub settings we configured in [Chapter 3: Application Settings](Chapter 3: Application Settings.md).

```python
# Imagine this is inside a bot handler
from bot.services.github_store import GitHubFileStore
from bot.config import get_settings

# 1. Get the bot's instructions (settings)
settings = get_settings()

# 2. Create our GitHub librarian, giving it the instructions
store = GitHubFileStore(settings)
```
Here, we create an object named `store` which is our `GitHubFileStore` instance, initialized with all the GitHub-related information from our application settings.

Now, let's see `fetch` and `commit` in action:

```python
# ... (Continuing from above, inside a bot handler)

# 3. Ask the librarian to fetch the current rules file
try:
    current_file_data = await store.fetch()
    current_text = current_file_data["text"]
    current_sha = current_file_data["sha"] # GitHub also gives us a 'signature' (SHA)
    print(f"Fetched rules:\n{current_text}")
except Exception as e:
    print(f"Failed to fetch file: {e}")
    # Handle error, maybe tell the user it failed
    return

# 4. Modify the rules (this would be done by Rule Management Logic)
new_rule = "DOMAIN-SUFFIX,example.com,Proxy"
updated_text = current_text + "\n" + new_rule
print(f"New rules:\n{updated_text}")

# 5. Ask the librarian to commit the updated rules back
try:
    commit_message = f"Add new rule: {new_rule}"
    author_name = "Telegram User" # In real bot, this would be user's name
    author_email = "bot@example.com"
    await store.commit(updated_text, commit_message, author_name, author_email, base_sha=current_sha)
    print(f"Successfully committed changes!")
except Exception as e:
    print(f"Failed to commit file: {e}")
    # Handle error, maybe tell the user it failed
```
In this example:
*   `await store.fetch()` goes out to GitHub, downloads the file content, and also gets a special `sha` (a unique signature of the file's current state).
*   We then simulate adding a `new_rule` to the `current_text`.
*   `await store.commit(...)` then sends this `updated_text` back to GitHub, along with a message about the change, and importantly, the `current_sha` we got earlier. This `sha` is crucial for GitHub to ensure we're modifying the *latest* version of the file and not overwriting someone else's changes accidentally.

## Under the Hood: The Librarian's Secret Methods

Let's peel back the curtain and see how our `GitHubFileStore` librarian actually performs its duties. All the magic happens in `bot/services/github_store.py`.

### The Core Flow: Fetching a File

When the bot asks to `fetch` a file, here's a simplified sequence of events:

```mermaid
sequenceDiagram
    participant Bot
    participant GitHubFileStore
    participant GitHub_API

    Bot->>GitHubFileStore: fetch()
    GitHubFileStore->>GitHub_API: Request file content for path/branch
    Note over GitHubFileStore: Includes authentication token
    GitHub_API->>GitHubFileStore: Sends file content (Base64) + SHA
    GitHubFileStore->>GitHubFileStore: Decodes Base64 to readable text
    GitHubFileStore->>Bot: Returns readable text + SHA
```

### The Core Flow: Committing a File

And when the bot asks to `commit` a file:

```mermaid
sequenceDiagram
    participant Bot
    participant GitHubFileStore
    participant GitHub_API

    Bot->>GitHubFileStore: commit(new_text, message, sha)
    GitHubFileStore->>GitHubFileStore: Encodes new_text to Base64
    GitHubFileStore->>GitHub_API: Send update request for file
    Note over GitHubFileStore: Includes authentication, Base64 content, SHA, commit message
    GitHub_API->>GitHubFileStore: Confirms file saved (or error)
    GitHubFileStore->>Bot: Reports success or failure
```

### Diving into the Code (`bot/services/github_store.py`)

The `GitHubFileStore` class uses Python's `aiohttp` library to make asynchronous web requests to GitHub.

First, the `GitHubFileStore` is initialized with the settings from `bot/config.py`:

```python
# File: bot/services/github_store.py (simplified)
from bot.config import Settings
import logging # For showing messages in the console
import aiohttp # For making web requests
import base64 # For encoding/decoding file content

logger = logging.getLogger(__name__)

class GitHubFileStore:
    def __init__(self, settings: Settings) -> None:
        # We store the GitHub details from our settings
        self.owner = settings.github_owner
        self.repo = settings.github_repo
        self.path = settings.github_path
        self.branch = settings.github_branch
        self.token = settings.github_token

    # This creates the special 'headers' needed for GitHub to authenticate us
    async def _headers(self) -> dict[str, str]:
        return {
            "Authorization": f"Bearer {self.token}", # Our secret token
            "Accept": "application/vnd.github+json",
            "User-Agent": "tg-shadowrocket-bot/1.0",
        }
```
The `__init__` method simply takes the `settings` object and stores all the GitHub-related information. The `_headers` method prepares the necessary information, especially your `GITHUB_TOKEN`, so GitHub knows it's an authorized request.

#### The `fetch` Method

This is how our librarian retrieves the "book":

```python
# File: bot/services/github_store.py (simplified)
# ... (inside GitHubFileStore class) ...

    async def fetch(self, retry: int = 2) -> dict[str, Any]:
        url = f"https://api.github.com/repos/{self.owner}/{self.repo}/contents/{self.path}"
        params = {"ref": self.branch} # Specify which branch to get the file from
        
        async with aiohttp.ClientSession() as s: # Start a web session
            async with s.get(url, headers=await self._headers(), params=params) as r:
                r.raise_for_status() # Check if the request was successful
                data = await r.json() # Get the response data
                
                # GitHub sends content in a special encoded format (Base64)
                content = base64.b64decode(data["content"]).decode("utf-8")
                
                # Return the file's text and its unique signature (SHA)
                return {"sha": data["sha"], "text": content}
        # ... (error handling and retries omitted for brevity, but they are there!)
```
The `fetch` method constructs the correct URL for the GitHub API, uses `aiohttp` to send a `GET` request, and then decodes the `Base64` content into human-readable text. It also returns the `sha` (a unique identifier for that specific version of the file) which is crucial for `commit`. The `retry` parameter allows it to try again if GitHub is temporarily busy.

#### The `commit` Method

This is how our librarian saves the updated "book":

```python
# File: bot/services/github_store.py (simplified)
# ... (inside GitHubFileStore class) ...

    async def commit(self, new_text: str, message: str, author_name: str | None, author_email: str | None, base_sha: str, retry: int = 2) -> dict[str, Any]:
        url = f"https://api.github.com/repos/{self.owner}/{self.repo}/contents/{self.path}"
        payload = {
            "message": message, # The commit message
            "content": base64.b64encode(new_text.encode("utf-8")).decode("ascii"), # New text, Base64 encoded
            "branch": self.branch, # Which branch to commit to
            "sha": base_sha, # The signature of the version we're updating
        }
        # Optionally add author info
        if author_name and author_email:
            payload["author"] = {"name": author_name, "email": author_email}
        
        async with aiohttp.ClientSession() as s: # Start a web session
            async with s.put(url, headers=await self._headers(), json=payload) as r:
                r.raise_for_status() # Check if the request was successful
                logger.info(f"GitHub commit success: {message}")
                return await r.json() # Return confirmation from GitHub
        # ... (error handling, including special handling for 409 conflicts and retries, omitted for brevity)
```
The `commit` method also builds the correct URL. It creates a `payload` (a package of data) containing the commit message, the new file content (encoded in Base64), the target branch, and the `base_sha` (the `sha` of the version *before* our changes). It sends a `PUT` request to GitHub.

One important detail in the full `commit` method is how it handles `409 Conflict` errors. This error means someone else might have changed the file *after* our bot `fetch`ed it but *before* our bot tried to `commit` its changes. In such cases, the librarian smartly `fetch`es the *very latest* version again, updates the `sha`, and then tries to `commit` again. This helps prevent accidentally overwriting concurrent changes.

#### Helper Methods for Commit Messages

The `GitHubFileStore` also includes small helper methods to create clear and informative commit messages and comments within the rule file itself:

```python
# File: bot/services/github_store.py (simplified)
# ... (inside GitHubFileStore class) ...

    @staticmethod
    def commit_message_add(rule_line: str, username: str | None) -> str:
        # Generates a commit message like "Add rule: DOMAIN-SUFFIX,example.com,Proxy by @username"
        u = f" by @{username}" if username else ""
        return f"Add rule: {rule_line}{u}"

    @staticmethod
    def added_comment(username: str | None, now: dt.datetime | None = None) -> str:
        # Generates a comment like "# Added: 2023-10-27 10:30:00 UTC | User: @username"
        # This can be inserted directly into the rule file.
        uname = f"@{username}" if username else "unknown"
        # ... (datetime formatting) ...
        return f"# Added: {ts} | User: {uname}"
```
These static methods make sure that when rules are added or deleted, the commit history on GitHub (and optionally the comments inside your rule file) clearly state what change was made and by whom. This helps you track modifications to your configuration over time.

## Conclusion

The `GitHubFileStore` is the diligent librarian of our bot, handling all the complex interactions with GitHub's API. It expertly `fetch`es the latest Shadowrocket rules and `commit`s any modifications, taking care of authentication, data encoding, and even handling network issues or conflicts. This abstraction is vital because it allows the rest of our bot to simply "ask for the rules" or "save the rules" without needing to understand the intricate details of GitHub's inner workings.

Now that our bot knows *how* to store and retrieve files from GitHub, the next logical step is to understand *what* it stores and how it manages the rules within that file. That's what we'll explore in the next chapter: [[Rule Management Logic|Chapter 5: Rule Management Logic]].
