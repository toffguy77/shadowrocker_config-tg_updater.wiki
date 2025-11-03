# Chapter 7: Operational Metrics

In [Chapter 6: Input Validation](Chapter 6: Input Validation.md), we learned how our bot carefully checks user input to prevent errors. That's great for reliability! But imagine running your bot for days, weeks, or even months. How do you know if it's actually doing well? Is it used frequently? Are there a lot of errors that you don't notice? Is GitHub responding quickly, or is it causing delays?

This is where **Operational Metrics** come in. Think of this as the bot's "scorekeeper" or "health monitor." It provides real-time insights into how your bot is performing and what it's doing. Instead of just running quietly, the bot can now tell you its "vital signs," like:

*   How many rules were added or deleted today?
*   How long does it take to save changes to GitHub?
*   Are users mostly providing valid input, or are there many typos and errors?
*   Are there any unexpected errors when talking to GitHub?

By tracking these "scores," administrators can quickly understand if the bot is healthy, popular, or encountering any issues, helping them keep it running smoothly.

## The Problem: Flying Blind

Without operational metrics, managing a bot is like driving a car without a dashboard. You know it's moving, but you don't know your speed, fuel level, or if the engine is overheating. When something goes wrong (e.g., rules aren't being saved, or the bot seems slow), it's very hard to figure out *why* or *what changed*. You're essentially "flying blind."

## The Solution: Prometheus and Grafana

Our bot solves this by using a powerful system for collecting and visualizing data:

1.  **Prometheus**: This is the "scorekeeper" engine. Our bot is set up to record specific events (like a rule being added) as "metrics" that Prometheus can collect. It exposes this data through a special dedicated port on the bot's server.
2.  **Grafana**: This is like the "dashboard designer." Once Prometheus collects the data, Grafana can connect to Prometheus and create beautiful, easy-to-understand graphs and charts. These dashboards let you see trends, spot problems, and understand your bot's activity at a glance.

This system gives you transparency into your bot's operations, transforming it from a "black box" into a transparent, observable assistant.

## Key Concepts: Counting and Timing

Operational metrics often fall into two main categories, handled by different types of "scorecards":

| Scorecard Type | What it Tracks                             | Example                                                  |
| :------------- | :----------------------------------------- | :------------------------------------------------------- |
| **Counters**   | How many times something *happened*.       | Number of rules added, valid inputs, GitHub errors.      |
| **Histograms** | How long something *took* to complete.     | Time to fetch a file from GitHub, time to commit changes. |

### 1. Counters: Just Keep Counting Up!

A counter is the simplest metric. Every time a specific event occurs, the counter for that event just goes up by one (or more). It never goes down.

For example:
*   `rules_added_total`: Increments every time a new rule is successfully added.
*   `input_valid_total{type="DOMAIN"}`: Increments every time a user provides a valid domain. The `{type="DOMAIN"}` part is a "label" that helps categorize *which* type of input was valid.
*   `github_errors_total{operation="fetch"}`: Increments when there's an error trying to fetch a file from GitHub.

### 2. Histograms: Understanding Performance

A histogram is more advanced. It not only tells you how many times something happened but also helps you understand the *distribution* of how long it took. For instance, most GitHub commits might take less than 0.5 seconds, but occasionally one might take 2 seconds. A histogram collects this timing data and groups it into "buckets" (e.g., 0-0.1s, 0.1-0.25s, etc.), giving you insights into performance patterns.

For example:
*   `github_fetch_seconds`: Records the time it takes to retrieve a file from GitHub.
*   `github_commit_seconds`: Records the time it takes to save a file back to GitHub.

## How to Use: Monitoring Your Bot's Health

To make use of operational metrics, you need to:

### 1. Configure the Metrics Port

The bot needs to know which network address and port to use for exposing its metrics data. This is set in your bot's [Application Settings](Chapter 3: Application Settings.md), specifically the `METRICS_ADDR` variable in your `.env` file.

```dotenv
# File: .env
# ... other settings ...
METRICS_ADDR=0.0.0.0:9123 # This tells the bot to expose metrics on port 9123
```
Here, `0.0.0.0` means the metrics server will listen on all available network interfaces, and `9123` is the port number. You can change `9123` to another port if needed.

### 2. Access the Metrics Data

Once your bot is running, it will automatically start a small web server in the background that serves the metrics data. You can access this data directly by opening a web browser or using a tool like `curl` (a command-line tool for making web requests).

If your bot is running on the same machine you're using, and you configured `METRICS_ADDR=0.0.0.0:9123`, you can open your terminal and type:

```bash
curl http://localhost:9123/metrics
```

You'll see a lot of text output, something like this:

```
# HELP rules_added_total Number of rules added
# TYPE rules_added_total counter
rules_added_total 5
# HELP input_valid_total Valid user inputs
# TYPE input_valid_total counter
input_valid_total{type="DOMAIN"} 10
input_valid_total{type="IP-CIDR"} 2
# HELP github_fetch_seconds Time spent fetching file from GitHub
# TYPE github_fetch_seconds histogram
github_fetch_seconds_bucket{le="0.05"} 12
github_fetch_seconds_bucket{le="0.1"} 15
# ... more metrics ...
```
This raw data is what Prometheus will "scrape" (periodically collect) to build its database. Then, Grafana can connect to Prometheus to draw graphs from this data.

## Under the Hood: The Bot's Scorekeeper in Action

Let's see how the bot's scorekeeper is set up and used.

### The Metrics Flow

```mermaid
sequenceDiagram
    participant Bot Startup
    participant Metrics System
    participant Bot Component (e.g., AddRule Handler)
    participant GitHubFileStore
    participant Monitoring System (Prometheus/Grafana)

    Bot Startup->>Metrics System: Start metrics server (background)
    Note over Metrics System: Server listens on 0.0.0.0:9123

    Bot Component (e.g., AddRule Handler)->>Bot Component (e.g., AddRule Handler): User adds rule
    Bot Component (e.g., AddRule Handler)->>Metrics System: Increment RULES_ADDED counter

    Bot Component (e.g., AddRule Handler)->>GitHubFileStore: Save changes (start timer)
    GitHubFileStore->>GitHubFileStore: ... GitHub API call ...
    GitHubFileStore->>Bot Component (e.g., AddRule Handler): GitHub response (stop timer)
    Bot Component (e.g., AddRule Handler)->>Metrics System: Observe GITHUB_COMMIT_SECONDS duration

    Monitoring System (Prometheus/Grafana)->>Metrics System: Periodically scrape /metrics
    Metrics System-->>Monitoring System (Prometheus/Grafana): Send current metric data
    Note over Monitoring System (Prometheus/Grafana): Visualizes data on dashboards
```

### 1. Defining the Scorecards (`bot/metrics.py`)

The `bot/metrics.py` file is where all our "scorecards" (Counters and Histograms) are defined. It tells the metrics system what events we care about and how to measure them.

```python
# File: bot/metrics.py
import logging
from prometheus_client import Counter, Histogram, start_http_server

# Counters: For counting events
RULES_ADDED = Counter("rules_added_total", "Number of rules added")
RULES_DELETED = Counter("rules_deleted_total", "Number of rules deleted")
INPUT_VALID = Counter("input_valid_total", "Valid user inputs", ["type"]) # Has a 'type' label
INPUT_INVALID = Counter("input_invalid_total", "Invalid user inputs", ["type"])
GITHUB_ERRORS = Counter("github_errors_total", "GitHub API errors", ["operation"])

# Histograms: For measuring durations
GITHUB_FETCH_SECONDS = Histogram(
    "github_fetch_seconds",
    "Time spent fetching file from GitHub",
    buckets=(0.05, 0.1, 0.25, 0.5, 1, 2, 5), # Define time buckets
)
GITHUB_COMMIT_SECONDS = Histogram(
    "github_commit_seconds",
    "Time spent committing file to GitHub",
    buckets=(0.05, 0.1, 0.25, 0.5, 1, 2, 5),
)

def start_metrics_server(addr: str) -> None:
    host, _, port_str = addr.partition(":")
    host = host or "0.0.0.0"
    port = int(port_str or 9123)
    logging.getLogger(__name__).info("Starting Prometheus metrics server", extra={"host": host, "port": port})
    start_http_server(port, addr=host) # Starts the server in a new thread
```
In this snippet:
*   `Counter(...)` creates a new counter. The second argument is a description that shows up in the `/metrics` output. Some counters also have a list of `labels` (e.g., `["type"]`) which allow you to break down the count by categories.
*   `Histogram(...)` creates a new histogram. It also defines `buckets`, which are the time intervals it uses to categorize durations.
*   `start_metrics_server` is a helper function that takes the `host:port` address from your settings and uses `prometheus_client.start_http_server` to start the metrics server. This server runs in a separate background thread, so your main bot application can continue running without interruption.

### 2. Starting the Metrics Server (`bot/main.py`)

The `bot/main.py` file is the bot's main entry point, and it's responsible for starting the metrics server right when the bot begins.

```python
# File: bot/main.py
# ... imports ...
from bot.config import get_settings
from bot.metrics import start_metrics_server # Our function to start metrics

async def main() -> None:
    settings = get_settings() # Load all our bot settings (including METRICS_ADDR)
    # ... setup logging ...

    start_metrics_server(settings.metrics_addr) # Start the metrics server!

    # ... rest of bot setup and start_polling ...
```
The line `start_metrics_server(settings.metrics_addr)` tells the bot to spin up its metrics server immediately using the address specified in your `.env` file.

### 3. Using the Scorecards (Conceptual Example)

While the full code where metrics are incremented isn't shown in the provided snippets (it's spread across various handlers and services), here's how you would conceptually use these scorecards within the bot's logic:

```python
# Imagine this is inside an add_rule handler
from bot.metrics import RULES_ADDED, INPUT_VALID
import time # For timing operations

async def process_add_rule_command(user_input: str, rule_type: str) -> None:
    # ... validate input ...
    if is_valid(user_input):
        INPUT_VALID.labels(type=rule_type).inc() # Record valid input for this type

        start_time = time.monotonic() # Start timing for GitHub operation
        # ... logic to fetch, modify, and commit to GitHub ...
        # (This might be in GitHubFileStore, which also uses metrics)

        # After successful commit:
        RULES_ADDED.inc() # Increment the counter for added rules
        end_time = time.monotonic()
        GITHUB_COMMIT_SECONDS.observe(end_time - start_time) # Record the duration

    else:
        INPUT_INVALID.labels(type=rule_type).inc() # Record invalid input
        # ... send error message to user ...

# Imagine this is inside GitHubFileStore's commit method
from bot.metrics import GITHUB_ERRORS, GITHUB_COMMIT_SECONDS
import time

async def commit_to_github(data: str) -> None:
    start_time = time.monotonic()
    try:
        # ... perform GitHub API call ...
        end_time = time.monotonic()
        GITHUB_COMMIT_SECONDS.observe(end_time - start_time) # Record success duration
    except Exception:
        GITHUB_ERRORS.labels(operation="commit").inc() # Record a GitHub commit error
        raise # Re-raise the error
```
In these conceptual examples, you can see how:
*   `RULES_ADDED.inc()` simply increases the counter by one.
*   `INPUT_VALID.labels(type=rule_type).inc()` increases the counter *specifically* for the given rule type.
*   `GITHUB_COMMIT_SECONDS.observe(duration)` records how long a GitHub operation took.
*   `GITHUB_ERRORS.labels(operation="commit").inc()` tracks specific types of errors.

This lightweight way of recording events throughout the bot's code allows the metrics system to gather a comprehensive picture of its operations without slowing down the bot's main functions.

## Conclusion

Operational Metrics are essential for understanding your bot's behavior, health, and usage patterns. By setting up the bot to expose metrics via Prometheus (the "scorekeeper") and visualizing them with tools like Grafana (the "dashboard"), you gain invaluable insights. This allows you to monitor, troubleshoot, and ensure your bot continues to be a reliable and efficient assistant for managing your Shadowrocket configuration.