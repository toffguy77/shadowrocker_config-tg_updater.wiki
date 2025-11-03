# Chapter 5: Rule Management Logic

In [Chapter 4: GitHub File Storage](Chapter 4: GitHub File Storage.md), we explored how our bot's "librarian" (`GitHubFileStore`) fetches your Shadowrocket rules file from GitHub and saves it back. Now, imagine that file arrives at the bot's desk. It's just a long string of text! How does the bot understand what's a rule, what's a comment, and how does it actually *change* a rule?

This is where **Rule Management Logic** comes in. Think of this as the bot's "rulebook editor." It's the part of our system responsible for reading that raw text file, understanding each individual rule, making changes like adding or deleting rules, and then writing everything back into the correct format that Shadowrocket understands.

## The Problem: Raw Text is Hard to Manage

When your rules file is just plain text, it's like a messy notepad:

```
# This is a comment
DOMAIN-SUFFIX,example.com,PROXY
IP-CIDR,10.0.0.0/8,DIRECT
# Another comment
```

If you wanted to:
*   Find `example.com` and change its policy.
*   Add a new rule without messing up the existing ones.
*   Delete an old rule.

Doing this by directly editing the text character by character is prone to errors. It's especially tricky because Shadowrocket rules have a specific format (e.g., `TYPE,VALUE,POLICY`).

## The Solution: Understanding and Structuring Rules

Our Rule Management Logic solves this by converting the raw text into a structured format that the bot can easily work with, and then converting it back. It defines:

1.  **What a `Rule` looks like**: A specific instruction for Shadowrocket (e.g., `DOMAIN-SUFFIX` for `example.com` with `PROXY`).
2.  **What a `Line` looks like**: Each line in the file can be a `Rule`, a `comment`, or something `other`.
3.  **Tools to manipulate rules**: Functions to parse text, render lines, add, delete, and find rules.

This structured approach makes managing your Shadowrocket configuration much safer and easier for the bot.

## The Bot's Rulebook: `Rule` and `Line`

Let's look at the basic building blocks that the Rule Management Logic uses to understand your configuration.

### What is a `Rule`?

A `Rule` is a single instruction for Shadowrocket. It has three main parts:

*   **Type**: What kind of rule it is (e.g., `DOMAIN-SUFFIX`, `IP-CIDR`).
*   **Value**: The specific domain, IP address, or keyword (e.g., `example.com`, `10.0.0.0/8`).
*   **Policy (Optional)**: What Shadowrocket should do with traffic matching this rule (e.g., `PROXY`, `DIRECT`, `REJECT`). Some rules files might not include the policy, so it's optional.

These types and policies are defined using special `Enum`s (short for "enumeration") in `bot/models/enums.py`. Think of `Enums` as a predefined list of valid options, which helps prevent typos and makes the code clearer.

```python
# File: bot/models/enums.py (simplified)
from enum import Enum

class RuleType(str, Enum):
    DOMAIN_SUFFIX = "DOMAIN-SUFFIX"
    DOMAIN = "DOMAIN"
    IP_CIDR = "IP-CIDR"
    # ... other types ...

class Policy(str, Enum):
    PROXY = "PROXY"
    DIRECT = "DIRECT"
    REJECT = "REJECT"
```
This code defines the specific words (`DOMAIN-SUFFIX`, `PROXY`, etc.) that Shadowrocket expects.

Our bot represents a `Rule` using a `dataclass`. A `dataclass` is just a simple way to create objects that primarily store data.

```python
# File: bot/services/rules_file.py (simplified)
from dataclasses import dataclass
from typing import Optional
from bot.models.enums import Policy, RuleType

@dataclass
class Rule:
    type: RuleType
    value: str
    policy: Optional[Policy] # Policy is optional
```
This `Rule` dataclass helps the bot store and work with each rule's specific details.

### What is a `Line`?

Your Shadowrocket configuration file isn't just rules; it also has comments, blank lines, or potentially lines that don't follow the rule format. The `Line` dataclass helps us keep track of *every single line* from the original file, not just the rules.

```python
# File: bot/services/rules_file.py (simplified)
@dataclass
class Line:
    kind: str  # Can be "comment", "rule", or "other"
    text: str  # The original text of the line
    rule: Optional[Rule] = None # If 'kind' is "rule", this holds the parsed Rule object
```
So, if a line is a rule, the `Line` object will contain the original `text` *and* a parsed `Rule` object. If it's a comment, it will just store the `text` and its `kind` will be "comment". This is important for preserving the exact structure and comments of your original file when the bot makes changes.

## How the "Rulebook Editor" Works (Step-by-Step)

Let's follow the journey of adding a new rule through the bot:

```mermaid
sequenceDiagram
    participant Bot_Handler
    participant GitHubFileStore
    participant RuleManagementLogic
    participant Raw_File_Text

    Bot_Handler->>GitHubFileStore: fetch()
    GitHubFileStore->>Raw_File_Text: Get content
    Raw_File_Text-->>GitHubFileStore: Current rule text
    GitHubFileStore-->>Bot_Handler: Current rule text (e.g., "DOMAIN,old.com")

    Bot_Handler->>RuleManagementLogic: parse_text(current_rule_text)
    RuleManagementLogic->>RuleManagementLogic: Understands each line
    RuleManagementLogic-->>Bot_Handler: List of structured Line objects

    Bot_Handler->>RuleManagementLogic: add_rule(list_of_lines, new_rule, comment)
    RuleManagementLogic->>RuleManagementLogic: Adds new Line objects for comment and rule
    RuleManagementLogic-->>Bot_Handler: Updated list of Line objects

    Bot_Handler->>RuleManagementLogic: render_lines(updated_list_of_lines)
    RuleManagementLogic->>RuleManagementLogic: Converts to text, removes policies
    RuleManagementLogic-->>Bot_Handler: Updated rule text (e.g., "DOMAIN,old.com\n# Added\nDOMAIN,new.com")

    Bot_Handler->>GitHubFileStore: commit(updated_rule_text)
    GitHubFileStore->>Raw_File_Text: Save content
    Raw_File_Text-->>GitHubFileStore: Confirmation
    GitHubFileStore-->>Bot_Handler: Success!
```

As you can see, the `RuleManagementLogic` (which lives in `bot/services/rules_file.py`) is crucial for transforming the text into something usable and back again.

## Under the Hood: The Editor's Tools

Let's look at the key functions in `bot/services/rules_file.py` that make this rule management possible.

### 1. Understanding the Text: `parse_text`

This function is like the editor reading the raw rulebook. It takes the full text content of your Shadowrocket file and breaks it down into a list of `Line` objects.

```python
# File: bot/services/rules_file.py (simplified)
def parse_text(text: str) -> List[Line]:
    lines: List[Line] = []
    for raw in text.splitlines():
        # If line is empty or starts with #, it's a comment
        if not raw or raw.lstrip().startswith("#"):
            lines.append(Line(kind="comment", text=raw))
            continue
        
        # Try to match the rule format (e.g., TYPE,VALUE,POLICY)
        m = RULE_RE.match(raw) # RULE_RE is a special pattern (regex)
        if m:
            # If it matches, extract type, value, policy
            rtype_raw, value, policy_raw = m.group(1), m.group(2), m.group(3)
            try:
                # Convert raw text to our RuleType and Policy enums
                rtype = RuleType(rtype_raw)
                policy = Policy(policy_raw) if policy_raw else None
                rule = Rule(type=rtype, value=value.strip(), policy=policy)
                lines.append(Line(kind="rule", text=raw, rule=rule))
                continue
            except Exception:
                # If parsing enums fails, it's an "other" line
                pass
        
        # If it's not a comment and doesn't match a rule, it's "other"
        lines.append(Line(kind="other", text=raw))
    return lines
```
This function iterates through each line of the input text. It first checks for comments or blank lines. Then, it uses a regular expression (`RULE_RE`) to try and recognize the `TYPE,VALUE,POLICY` format. If it successfully parses a rule, it creates a `Line` with `kind="rule"` and the associated `Rule` object. Otherwise, it labels the line as `kind="other"`.

### 2. Writing Back to Text: `render_lines`

Once the bot has made changes to the list of `Line` objects, this function is used to convert them back into the plain text format that Shadowrocket expects and that the `GitHubFileStore` can save.

```python
# File: bot/services/rules_file.py (simplified)
def render_lines(lines: List[Line]) -> str:
    if not lines:
        return ""
    # Join all rendered lines with newline characters
    return "\n".join(_render_line(l) for l in lines) + "\n"

def _render_line(line: Line) -> str:
    if line.kind != "rule" or not line.rule:
        # If it's not a rule or has no rule object, use its original text
        return line.text
    
    r = line.rule
    # Shadowrocket config files often don't require the third column (policy)
    # We always render rules in the two-column format (TYPE,VALUE)
    return f"{r.type.value},{r.value}"
```
The `render_lines` function iterates through each `Line` object. For actual rules, it uses `_render_line` to format them specifically as `TYPE,VALUE` (notice it omits the `POLICY` part, as Shadowrocket often doesn't strictly require it in the file itself). For comments or other lines, it simply uses their original text. Finally, it joins all these lines back together with newlines.

### 3. Adding a Rule: `add_rule`

This function takes your current list of `Line` objects, a new `Rule` to add, and a comment to go along with it.

```python
# File: bot/services/rules_file.py (simplified)
def add_rule(lines: List[Line], rule: Rule, added_comment: str) -> List[Line]:
    new_lines = list(lines) # Create a copy to avoid changing the original list
    # Append the comment first, then the new rule
    new_lines.append(Line(kind="comment", text=added_comment))
    # For the new rule, the 'text' can be empty as it will be rendered by _render_line
    new_lines.append(Line(kind="rule", text="", rule=rule))
    return new_lines
```
The `add_rule` function simply appends a new `Line` object for the comment and another for the rule itself to the end of the list. It's important that it works on a *copy* of the list (`list(lines)`) so that it doesn't accidentally change the data while other parts of the bot might still be using it. This is a good programming practice called "immutability."

### 4. Deleting a Rule: `delete_rule`

Instead of truly removing a rule forever (which could be risky), our bot "soft-deletes" rules. This means it turns the rule into a comment so it's no longer active, but still visible in the file's history. It also adds a special "Removed" comment.

```python
# File: bot/services/rules_file.py (simplified)
def delete_rule(lines: List[Line], idx: int, removed_comment: str | None = None) -> List[Line]:
    new_lines = list(lines) # Work on a copy
    
    # Check if the index is valid and it's actually a rule line
    if idx < 0 or idx >= len(new_lines) or not (new_lines[idx].kind == "rule" and new_lines[idx].rule):
        return new_lines # Return unchanged if not valid
    
    target_rule = new_lines[idx].rule
    # Create the commented version of the rule: "# TYPE,VALUE"
    commented_text = f"# {rule_line(target_rule)}" 

    # Look at the line just before the rule
    prev_idx = idx - 1
    if prev_idx >= 0 and new_lines[prev_idx].text.strip().startswith("# Added:"):
        # If the previous line was an "# Added:" comment, replace or remove it
        if removed_comment:
            new_lines[prev_idx] = Line(kind="comment", text=removed_comment)
        else:
            del new_lines[prev_idx]
            idx -= 1 # The rule's index shifts up if we delete the previous line
    else:
        # If no "Added" comment above, just comment out the rule itself
        new_lines[idx] = Line(kind="comment", text=commented_text)
        if removed_comment:
            # Insert the new "Removed" comment just before the commented rule
            new_lines.insert(idx, Line(kind="comment", text=removed_comment))
            # The rule line itself is already handled above
    
    # Finally, ensure the rule at 'idx' (potentially shifted) is now a comment
    if new_lines[idx].kind == "rule": # This ensures it's always converted
         new_lines[idx] = Line(kind="comment", text=commented_text)

    return new_lines
```
This function is a bit more complex because it intelligently handles preceding "# Added:" comments. If a rule was previously marked as "Added," it either replaces that "Added" comment with a "Removed" comment or removes it entirely, then comments out the rule. If there's no "Added" comment, it just comments out the rule and inserts a "Removed" comment if provided. This preserves a clean history in your file.

### 5. Finding a Rule: `find_rule_index`

Before adding or deleting, the bot often needs to know if a specific rule already exists.

```python
# File: bot/services/rules_file.py (simplified)
def find_rule_index(lines: List[Line], rtype: RuleType, value: str) -> Optional[int]:
    for idx, l in enumerate(lines):
        # Check if the line is a rule and matches the type and value
        if l.kind == "rule" and l.rule and l.rule.type == rtype and l.rule.value == value:
            return idx # Return the index if found
    return None # Return None if not found
```
This function simply loops through all `Line` objects and returns the index (position) of the first `Rule` that matches the provided type and value.

### 6. Removing a Policy: `clear_policy`

Sometimes you might want to remove the third column (the policy) from a rule if it's not needed or handled globally.

```python
# File: bot/services/rules_file.py (simplified)
def clear_policy(lines: List[Line], idx: int) -> List[Line]:
    new_lines = []
    for i, l in enumerate(lines):
        if i == idx:
            # Found the target rule: create a NEW Rule object without policy
            assert l.kind == "rule" and l.rule
            new_rule = Rule(type=l.rule.type, value=l.rule.value, policy=None)
            new_lines.append(Line(kind=l.kind, text=l.text, rule=new_rule))
        else:
            # For other lines, just add them as is
            new_lines.append(l)
    return new_lines
```
This function also works on a copy. When it finds the rule at `idx`, it creates a *new* `Rule` object identical to the old one but with `policy=None`, and then creates a new `Line` object containing this updated rule. This ensures that the original `Rule` object and `Line` object are not modified, respecting "immutability."

## Conclusion

The **Rule Management Logic** is the bot's sophisticated "rulebook editor." It abstracts away the complexity of dealing with raw text files by converting them into structured `Rule` and `Line` objects. With powerful functions like `parse_text`, `render_lines`, `add_rule`, `delete_rule`, `find_rule_index`, and `clear_policy`, the bot can safely and efficiently manage your Shadowrocket configuration while preserving file integrity and human-readable comments.

Now that our bot understands how to manage the rules themselves, we need to ensure that the rules provided by the user are actually valid before attempting to save them. That's what we'll cover in the next chapter: [Input Validation](Chapter 6: Input Validation.md).
