# Qwen OAuth to OpenAPI Credentials Converter

This project provides a Python script to convert Qwen OAuth credentials to OpenAPI format credentials, making it easy to use Qwen's API with libraries that expect OpenAPI-style authentication.

## Files

1. [`qwen_oauth_to_openapi.py`](qwen_oauth_to_openapi.py) - The main script that converts Qwen OAuth credentials to OpenAPI format
2. [`agent.py`](agent.py) - A proof-of-concept implementation using the [agno](https://github.com/agno-agi/agno) agent framework

## Prerequisites

- Python 3.6+
- Required Python packages (install with `pip install`):
  - `requests`
  - `agno[openai]` (for the agent example)

## Installation

1. Clone or download this repository
2. Install the required dependencies:
   ```bash
   pip install requests
   pip install agno[openai]  # For the agent example
   ```

## Usage

### Credentials Conversion Script

The [`qwen_oauth_to_openapi.py`](qwen_oauth_to_openapi.py) script can be used both as a module and as a command-line tool.

#### As a Command-Line Tool

```bash
python qwen_oauth_to_openapi.py
```

To use a custom credentials file path:
```bash
python qwen_oauth_to_openapi.py --credentials /path/to/your/credentials.json
```

#### As a Module

```python
from qwen_oauth_to_openapi import get_openapi_credentials

# Get OpenAPI credentials (handles token refresh automatically)
creds = get_openapi_credentials()

# Access the credentials
api_key = creds['api_key']
base_url = creds['base_url']
model = creds['model']
```

### Credential File Format

The script expects a JSON file with Qwen OAuth credentials. By default, it looks for this file at `~/.qwen/oauth_creds.json`.

Example credential file format:
```json
{
  "access_token": "your_access_token",
  "refresh_token": "your_refresh_token",
  "expiry_date": 170000000,
  "resource_url": "https://dashscope.aliyuncs.com/compatible-mode/v1"
}
```

### Agno Agent Example

The [`agent.py`](agent.py) file demonstrates how to use the converted credentials with the agno agent framework:

```python
from agno.agent import Agent
from agno.models.openai.like import OpenAILike
from qwen_oauth_to_openapi import get_openapi_credentials

# Get credentials
creds = get_openapi_credentials()

# Use OpenAILike instead of OpenAIChat
model = OpenAILike(
    id=creds['model'],
    api_key=creds['api_key'],
    base_url=creds['base_url']
)

# Create agent
agent = Agent(
    model=model,
    name="Dublin Expert",
    instructions=["You are a Dublin travel expert."],
    markdown=True,
    use_json_mode=True
)

# Run a query
response = agent.run("Tell me about Dublin's best pubs in json")
print(response.content)
```

To run the example:
```bash
python agent.py
```

## How It Works

1. The script reads Qwen OAuth credentials from a JSON file
2. It checks if the access token is still valid
3. If the token is expired or will expire soon, it automatically refreshes the token using the refresh token
4. It converts the credentials to OpenAPI format with:
   - `api_key`: The access token
   - `base_url`: The API base URL (defaults to Qwen's compatible mode endpoint)
   - `model`: The default model name (`qwen3-coder-plus`)

## Configuration

By default, the script looks for credentials at `~/.qwen/oauth_creds.json`. You can specify a different path:
- As a command-line argument: `--credentials /path/to/file.json`
- As a parameter to the `get_openapi_credentials(custom_path)` function

## Error Handling

The script includes error handling for:
- Missing credential files
- Invalid JSON in credential files
- Token refresh failures
- Network errors during token refresh

If token refresh fails, the script will continue with the existing credentials, as they might still be valid.

## License

This project is licensed under the MIT License.