# Email Action Processor — Product Requirements Document

## Overview

A lightweight, self-hosted service that monitors an email inbox and executes actions based on incoming messages. The system is designed to be extensible, allowing new handlers to be added with minimal friction.

## Goals

- Provide a simple, reliable way to trigger automated actions via email
- Run indefinitely on a home server with minimal resource usage
- Make it easy to add new handlers for different email types
- Maintain clear visibility into what the system is doing

## Non-Goals

- Real-time processing (polling latency is acceptable)
- Running a mail server (we use an existing email provider)
- User-facing interface (CLI/logs are sufficient)
- Multi-user support

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Email Action Processor               │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   ┌───────────┐    ┌───────────┐    ┌───────────────┐  │
│   │   IMAP    │───▶│  Router   │───▶│   Handlers    │  │
│   │  Poller   │    │           │    │               │  │
│   └───────────┘    └───────────┘    │  ┌─────────┐  │  │
│                                      │  │ Hello   │  │  │
│                                      │  │ World   │  │  │
│                                      │  └─────────┘  │  │
│                                      │  ┌─────────┐  │  │
│                                      │  │ Future  │  │  │
│                                      │  │ Handler │  │  │
│                                      │  └─────────┘  │  │
│                                      └───────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Components

**IMAP Poller**: Connects to the configured email account, retrieves unread messages, and passes them to the router. Handles connection management, retries, and marking messages as processed.

**Router**: Examines each email (sender, subject, body) and determines which handler(s) should process it. Uses a simple matching system based on configurable rules.

**Handlers**: Modular units that perform actions. Each handler receives a parsed email object and does its work. Handlers are independent and don't know about each other.

## Functional Requirements

### Email Retrieval

- Connect to an IMAP server using credentials from configuration
- Poll for unread messages at a configurable interval (default: 5 minutes)
- Parse email headers, plain text body, and HTML body
- Handle connection failures gracefully with exponential backoff
- Mark messages as read after successful processing
- Optionally move processed messages to a designated folder

### Routing

- Match emails using the following match types:
  - `subject_contains` — case-insensitive substring match on subject
  - `subject_equals` — exact match on subject
  - `sender_contains` — case-insensitive substring match on sender address
  - `sender_equals` — exact match on sender address
- Multiple matchers within a handler combine with AND logic (all must match)
- Support multiple handlers for a single email
- Skip emails that match no handlers (log and mark as read)
- Configuration-driven routing rules

### Handler Interface

Matching is handled by the router based on configuration. Each handler only implements processing logic:

```python
class Handler:
    name: str                           # Unique identifier, matches config key
    
    def __init__(self, config: dict):
        """Receive handler-specific configuration."""
        pass
    
    def process(self, email: Email) -> Result:
        """Process the email. Return success/failure."""
        pass
```

The router calls `process()` only when the email matches all rules defined in the handler's `match` config.

### Hello World Handler

The initial implementation includes a single handler that:

- Logs the sender and subject to stdout
- Writes the email body to a file in the configured `output_dir`

Matching is configured in the config file (e.g., `subject_contains: "hello"`). This validates the entire pipeline without external dependencies.

### Logging

- Log all polling activity (connected, checked, found N messages)
- Log routing decisions (email X matched handler Y)
- Log handler results (success/failure with details)
- Support log levels (debug, info, warn, error)
- Write logs to stdout (for systemd/docker compatibility)

## Configuration

Configuration via environment variables and/or a config file:

```yaml
# config.yaml
imap:
  host: imap.gmail.com
  port: 993
  username: ${EMAIL_USERNAME}
  password: ${EMAIL_PASSWORD}
  folder: INBOX
  poll_interval_seconds: 300

processing:
  processed_folder: Processed    # Optional: move processed emails here
  mark_as_read: true

handlers:
  hello_world:
    enabled: true
    output_dir: ./output         # Handler-specific config
    match:
      subject_contains: "hello"

logging:
  level: info
```

Sensitive values (credentials) should be providable via environment variables.

### Handler Configuration

Each handler defines its own configuration schema beyond the common `enabled` and `match` fields. The handler is responsible for validating and using its specific config.

For example, the hello_world handler uses `output_dir` to know where to write files. A future YNAB handler might require `api_key` and `budget_id`:

```yaml
handlers:
  hello_world:
    enabled: true
    output_dir: ./output
    match:
      subject_contains: "hello"

  ynab_amazon:
    enabled: true
    api_key: ${YNAB_API_KEY}
    budget_id: abc-123
    account_id: def-456
    match:
      sender_contains: "@amazon.com"
      subject_contains: "your order"
```

### Match Rules

Multiple match rules within a handler combine with AND logic — all must match for the handler to process the email.

```yaml
# This handler only matches emails where:
# - sender contains "@amazon.com" AND
# - subject contains "order"
ynab_amazon:
  enabled: true
  match:
    sender_contains: "@amazon.com"
    subject_contains: "order"
```

Available match types:

| Match Type | Behavior |
|------------|----------|
| `subject_contains` | Case-insensitive substring match on subject |
| `subject_equals` | Exact match on subject |
| `sender_contains` | Case-insensitive substring match on sender |
| `sender_equals` | Exact match on sender |

## Technical Requirements

### Language & Runtime

- Python 3.10+
- No external services required beyond the email provider
- Minimal dependencies (standard library where possible)

### Dependencies

- `imaplib` / `email` (standard library) — IMAP and email parsing
- `pyyaml` — Configuration parsing
- Optional: `structlog` or similar for structured logging

### Deployment

- Runnable directly via `python -m email_processor`
- Provide a systemd unit file for running as a service
- Optionally provide a Dockerfile

### Directory Structure

```
email-action-processor/
├── src/
│   └── email_processor/
│       ├── __init__.py
│       ├── __main__.py
│       ├── poller.py
│       ├── router.py
│       ├── models.py
│       └── handlers/
│           ├── __init__.py
│           ├── base.py
│           └── hello_world.py
├── config.example.yaml
├── requirements.txt
├── systemd/
│   └── email-processor.service
└── README.md
```

## Adding a New Handler

To add a new handler (e.g., for YNAB integration):

1. Create a new file in `handlers/` (e.g., `ynab.py`)
2. Implement the `Handler` interface
3. Add configuration block to config file with handler-specific settings
4. Handler is automatically discovered and registered

Example skeleton:

```python
# handlers/ynab.py
from .base import Handler, Email, Result

class YnabHandler(Handler):
    name = "ynab_amazon_order"
    
    def __init__(self, config):
        # Handler-specific config
        self.api_key = config["api_key"]
        self.budget_id = config["budget_id"]
        self.account_id = config["account_id"]
    
    def process(self, email: Email) -> Result:
        # Parse order total from email body
        # POST to YNAB API
        # Return Result(success=True/False, message="...")
        pass
```

Corresponding config:

```yaml
handlers:
  ynab_amazon_order:
    enabled: true
    api_key: ${YNAB_API_KEY}
    budget_id: abc-123
    account_id: def-456
    match:
      sender_contains: "@amazon.com"
      subject_contains: "order"
```

## Success Criteria

1. Service starts and connects to IMAP successfully
2. Service polls at configured interval
3. Sending an email with "hello" in the subject triggers the hello_world handler
4. Handler output appears in logs and output directory
5. Email is marked as read after processing
6. Service recovers from temporary connection failures
7. Service runs continuously for 7 days without intervention

## Future Considerations

- Web UI for viewing processing history
- Dead letter queue for failed processing
- Rate limiting for external API calls
- Secrets management integration (e.g., 1Password, Vault)
- Health check endpoint for monitoring
