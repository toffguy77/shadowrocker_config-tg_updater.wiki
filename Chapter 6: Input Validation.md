# Chapter 6: Input Validation

In [Chapter 5: Rule Management Logic](05_rule_management_logic_.md), we learned how our bot can intelligently read, understand, and modify your Shadowrocket rule file. It knows how to parse lines, add new rules, or turn old ones into comments. But what happens if you try to add a rule that's simply… wrong?

Imagine you're trying to add a new website domain to your Shadowrocket configuration. You tell the bot you want to add a domain, and then you accidentally type "not@a!real_domain" instead of "example.com". What should the bot do?

*   Should it just save "not@a!real_domain" to your file? If it did, Shadowrocket probably wouldn't understand it, and your configuration could break.
*   Or should it tell you, "Hey, that doesn't look like a real domain name"?

This is exactly the problem that **Input Validation** solves. Think of it as the bot's "quality control inspector" for any information you send it. Its job is to ensure that whatever you type follows the correct format and structure *before* the bot even tries to save it. This prevents bad data from ever reaching your important configuration file, making the bot much more reliable and helpful.

## The Problem: Garbage In, Garbage Out

Without input validation, our bot would be very trusting. If you asked it to add:
*   `DOMAIN-SUFFIX,this is not a domain,PROXY`
*   `IP-CIDR,999.999.999.999/100,DIRECT`
*   `DOMAIN-KEYWORD,bad%char$,PROXY`

...it would just try to save these malformed entries. This would lead to a configuration file that's either broken, or at best, full of rules that don't work. It's the classic "garbage in, garbage out" problem.

## The Solution: The `validators` Module

Our bot's solution is a dedicated `validators` module. This module contains a set of specialized tools, one for each type of rule (domains, IP addresses, keywords), that meticulously check the format of your input.

Here's what the `validators` do:

1.  **Check Format**: They verify if the text you provided actually looks like what it's supposed to be (e.g., does "google.com" look like a domain?).
2.  **Normalize**: If the input is valid but a bit messy (like " HTTPS://GOOgle.com/ "), they might clean it up and standardize it (e.g., turn it into "google.com").
3.  **Provide Clear Errors**: If the input is wrong, they don't just say "failed"; they give you a specific, helpful message about *why* it's wrong (e.g., "Domain cannot contain special characters").

This "quality control" step happens early in the process, catching mistakes before they can cause bigger problems.

## How It Works: Adding a Validated Rule (Step-by-Step)

Let's revisit our central use case: **Adding a new rule to your Shadowrocket configuration**. This time, we'll focus on the validation step.

1.  **You start the process**: You tell the bot you want to add a rule, and you choose its type (e.g., "Домен и поддомены").
2.  **You provide the value**: You type in your desired rule value, for instance, `google.com`.
3.  **The bot calls the validator**: Before doing anything else, the bot passes `google.com` to the appropriate validator (in this case, the domain validator).
4.  **Validator checks and normalizes**: The validator examines "google.com". It determines it's a valid domain and might normalize it to "google.com" (if you had typed something like "GOOGLE.COM"). It returns `True` (meaning "valid") and the normalized value.
5.  **Bot proceeds**: Since the input is valid, the bot proceeds to the next steps: checking for duplicates, asking for confirmation, and eventually [saving the rule to GitHub](Chapter 4: GitHub File Storage.md) using the [Rule Management Logic](05_rule_management_logic_.md).

But what if you typed `not@a!domain`?

1.  **The bot calls the validator**: It passes `not@a!domain` to the domain validator.
2.  **Validator checks and finds error**: The validator immediately spots the `@` and `!` characters, realizing this isn't a valid domain format. It returns `False` (meaning "invalid") and an error message like "Не удалось распознать домен...".
3.  **Bot informs you**: Since the input is invalid, the bot immediately tells you about the error message and asks you to try again, without even attempting to save the bad data.

### The Validator in Action (`bot/handlers/add_rule.py`)

The `on_enter_value` function in `bot/handlers/add_rule.py` is where the input from the user is first received and sent to the appropriate validator.

```python
# File: bot/handlers/add_rule.py (simplified)

# ... imports for different validators ...
from bot.validators.domain import normalize_domain_exact, normalize_domain_suffix
from bot.validators.ip import normalize_ip
from bot.validators.keyword import normalize_keyword

@router.message(AddRule.entering_value)
async def on_enter_value(m: Message, state: FSMContext, store: GitHubFileStore) -> None:
    # ... (code to get rule_type and value_raw) ...

    ok = False
    norm_value = ""
    error = ""
    
    # Based on the chosen rule_type, call the right validator
    if raw_type == RuleType.DOMAIN_SUFFIX.value:
        ok, res = normalize_domain_suffix(value_raw)
        norm_value = res if ok else ""
        error = res if not ok else ""
    elif raw_type == RuleType.IP_CIDR.value:
        ok, res = normalize_ip(value_raw)
        norm_value = res if ok else ""
        error = res if not ok else ""
    # ... (other rule types are handled similarly) ...

    if not ok: # If the validator says it's NOT ok
        await m.answer(f"❌ Ошибка ввода\n\n{error}\n\nПопробуйте ещё раз или /cancel")
        return # Stop processing, ask user to retry

    # If we reached here, the input is 'ok'
    await state.update_data(value=norm_value) # Store the cleaned-up value
    await state.set_state(AddRule.confirming) # Move to the next step
    # ... (rest of the logic for confirming and saving) ...
```
In this snippet, you can see how `on_enter_value` uses `if/elif` statements to pick the correct `normalize_` function based on the `raw_type` the user chose earlier. Each `normalize_` function returns `ok` (a `True`/`False` value) and either the `norm_value` (cleaned-up value) or an `error` message. If `ok` is `False`, the bot immediately sends an error message and stops, prompting the user to try again.

## Under the Hood: How the Validators Inspect Input

Our `validators` module contains several files, each responsible for a specific type of input. Let's look at how they perform their "quality control."

### The Validator's Flow

```mermaid
sequenceDiagram
    participant AddRule Handler
    participant Specific Validator
    participant User Input
    participant Validation Logic

    AddRule Handler->>Specific Validator: validate(User Input)
    Specific Validator->>Validation Logic: Check rules for User Input
    Validation Logic-->>Specific Validator: Is Valid and Normalized Value OR Error Message
    Specific Validator-->>AddRule Handler: (True, Normalized Value) OR (False, Error Message)
    Note over AddRule Handler: Uses result to proceed or show error
```

### 1. Validating Domains (`bot/validators/domain.py`)

This file contains functions to check if something is a valid domain. There are two main functions:

*   `normalize_domain_suffix`: For rules like `DOMAIN-SUFFIX` (e.g., `google.com` will match `mail.google.com`). This often returns the "registrable domain" (the main part of the domain, like `google.com` from `www.google.com`).
*   `normalize_domain_exact`: For rules like `DOMAIN` (e.g., `www.google.com` will only match `www.google.com`). This keeps the exact domain as provided.

Both functions use helper logic:

```python
# File: bot/validators/domain.py (simplified)
import re
from urllib.parse import urlparse # To help extract host from a URL

# A pattern to recognize typical domain name structure
DOMAIN_RE = re.compile(r"^([a-zA-Z0-9]([a-zA-Z0-9\-]{0,61}[a-zA-Z0-9])?\.)+[a-zA-Z]{2,}$")

def _clean_host(raw: str) -> str:
    s = raw.strip()
    if "://" in s: # If it looks like a full URL
        p = urlparse(s)
        host = p.netloc or p.path # Get just the hostname
    else:
        host = s
    # Remove any accidental paths, queries, or ports
    host = host.split("/")[0].split("?")[0].split(":")[0]
    return host.strip().strip(".").lower() # Clean up and lowercase

def normalize_domain_exact(raw: str) -> Tuple[bool, str]:
    host = _clean_host(raw)
    if not (3 <= len(host) <= 253): # Check overall length
        return False, "Не удалось распознать домен. (длина 3-253)"
    if any(len(label) > 63 for label in host.split('.')): # Check segment length
        return False, "Метка домена не может быть длиннее 63 символов."
    if not DOMAIN_RE.match(host): # Match against our domain pattern
        return False, "Не удалось распознать домен. Проверьте: латиница/цифры/.-"
    return True, host # All good!

# normalize_domain_suffix is similar but also tries to find the 'registrable' part
```
The `_clean_host` function is crucial for cleaning up user input that might be a full URL (like `https://example.com/path`) and extracting just the domain part (`example.com`). Both `normalize_domain_exact` and `normalize_domain_suffix` then perform checks on the length of the domain and its individual parts, and finally use a regular expression (`DOMAIN_RE`) to ensure the basic structure of a domain name is present.

### 2. Validating IP Addresses (`bot/validators/ip.py`)

This file handles `IP-CIDR` rules, ensuring the input is a valid IPv4 address or an IP range in CIDR format.

```python
# File: bot/validators/ip.py (simplified)
import ipaddress # Python's built-in module for IP addresses
from typing import Tuple

def normalize_ip(raw: str) -> Tuple[bool, str]:
    s = raw.strip()
    if '/' not in s: # If no CIDR mask, assume /32 (single IP)
        s = f"{s}/32"
    try:
        net = ipaddress.ip_network(s, strict=False) # Try to parse it
        if net.version != 4: # Only IPv4 is supported
            return False, "Только IPv4 поддерживается."
        if not (0 <= net.prefixlen <= 32): # Check subnet mask range
            return False, "Маска подсети должна быть 0..32."
        return True, f"{net.network_address}/{net.prefixlen}" # Return canonical format
    except Exception: # If ipaddress.ip_network() fails
        return False, "Некорректный IP-адрес или диапазон (ожидается IPv4 или IPv4/CIDR)."
```
The `normalize_ip` function uses Python's powerful `ipaddress` module to parse the input. It automatically assumes a `/32` mask if none is provided (meaning a single IP address). It then checks if it's an IPv4 address and if the subnet mask is within the valid range (0-32). If anything goes wrong, it catches the error and returns a clear message.

### 3. Validating Keywords (`bot/validators/keyword.py`)

For `DOMAIN-KEYWORD` rules, keywords need to be simple and easy to search. This validator ensures they don't contain special characters or spaces.

```python
# File: bot/validators/keyword.py (simplified)
import re
from typing import Tuple

# Pattern for keywords: 2-50 lowercase letters, numbers, or hyphens
KW_RE = re.compile(r"^[a-z0-9-]{2,50}$")

def normalize_keyword(raw: str) -> Tuple[bool, str]:
    s = raw.strip().lower() # Clean up spaces and lowercase
    if not KW_RE.match(s): # Match against our keyword pattern
        return False, (
            "Ключевое слово: 2–50 символов, только латиница/цифры/дефис, без пробелов."
        )
    return True, s # Valid keyword!
```
The `normalize_keyword` function first cleans up spaces and converts the input to lowercase. Then, it uses a regular expression (`KW_RE`) to enforce specific rules: the keyword must be between 2 and 50 characters long and can *only* contain lowercase letters, numbers, or hyphens. This ensures that keywords are consistent and won't cause issues in the configuration.

### Testing the Validators (`tests/unit/test_validators.py`)

Just like a good quality control inspector, these validators are themselves tested thoroughly. The `tests/unit/test_validators.py` file contains examples of both valid and invalid inputs, ensuring that the validators correctly accept good data and reject bad data with the right error messages.

```python
# File: tests/unit/test_validators.py (simplified)
import pytest
from bot.validators.domain import normalize_domain_exact
from bot.validators.ip import normalize_ip

def test_normalize_domain_exact_valid_url():
    # Test a valid URL that should be cleaned to a domain
    ok, val = normalize_domain_exact("https://Sub.Example.com/path?q=1")
    assert ok and val == "sub.example.com"

def test_normalize_domain_exact_invalid():
    # Test an clearly invalid domain
    ok, err = normalize_domain_exact("not_a_domain")
    assert not ok and "Не удалось распознать домен" in err

def test_normalize_ip_defaults_to_32():
    # Test an IP without a mask, should default to /32
    ok, val = normalize_ip("192.168.0.1")
    assert ok and val == "192.168.0.1/32"

def test_normalize_ip_invalid():
    # Test an IP that's out of range
    ok, err = normalize_ip("300.1.1.1/33")
    assert not ok and "Некорректный IP-адрес" in err
```
These tests are crucial to ensure the validators work as expected, catching potential issues early in development.

## Conclusion

Input Validation is the bot's essential "quality control inspector." By using the `validators` module, the bot ensures that all user input, whether it's a domain, IP address, or keyword, adheres to the correct format and structure *before* it's processed or saved. This prevents bad data from ever entering your Shadowrocket configuration, greatly improving the bot's reliability and providing helpful, specific error messages when mistakes are made. It ensures a smooth and error-free experience for managing your rules.

Now that our bot can confidently validate user input, how do we keep track of how often rules are added, deleted, or if validation fails? That's what we'll explore in the next chapter: [Operational Metrics](Chapter 7: Operational Metrics.md).
