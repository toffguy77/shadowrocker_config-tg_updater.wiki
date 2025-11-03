# Tutorial: shadowrocker_config-tg_updater

The Shadowrocket Config Telegram Updater is an interactive bot that allows *authorized users* to **manage Shadowrocket rules** stored in a GitHub repository. Users can *view, add, modify, and delete rules* directly through Telegram commands, with all changes **committed to GitHub** and conflicts handled automatically. It also includes *Prometheus metrics* for monitoring its operation.


## Visual Overview

```mermaid
flowchart TD
    A0["Telegram Bot Flow
"]
    A1["Application Settings
"]
    A2["GitHub File Storage
"]
    A3["Rule Management Logic
"]
    A4["User Access Control
"]
    A5["Input Validation
"]
    A6["Operational Metrics
"]
    A0 -- "Loads Settings" --> A1
    A0 -- "Orchestrates File Ops" --> A2
    A0 -- "Applies Rule Changes" --> A3
    A0 -- "Uses Validators" --> A5
    A0 -- "Reports Bot Actions" --> A6
    A1 -- "Provides GitHub Config" --> A2
    A1 -- "Defines Access Policy" --> A4
    A1 -- "Configures Metrics Server" --> A6
    A2 -- "Emits GitHub Metrics" --> A6
    A3 -- "Defines Rule Operations" --> A0
    A4 -- "Filters Bot Commands" --> A0
    A5 -- "Provides Input Checks" --> A0
```

## Chapters

1. [Telegram Bot Flow
](Chapter 1: Telegram Bot Flow.md)
2. [User Access Control
](Chapter 2: User Access Control.md)
3. [Application Settings
](Chapter 3: Application Settings.md)
4. [GitHub File Storage
](Chapter 4: GitHub File Storage.md)
5. [Rule Management Logic
](05_rule_management_logic_.md)
6. [Input Validation
](Chapter 6: Input Validation.md)
7. [Operational Metrics
](Chapter 7: Operational Metrics.md)
