# 📊 Rate Limiting

## Overview
Rate limiting is a key security and performance feature in **Data Sentinel**. It protects the API from abuse by restricting how frequently a client (user or IP address) can make requests within a specified time window.

## ⚙️ How It Works

- **Client Tracking**: Each request is associated with a client — identified by either their Firebase UID (securely hashed) or IP address.
- **Sliding Window**: The system uses a time-based window (e.g., 60 seconds) to count how many requests a client has made.
- **Blocking**: If a client exceeds the allowed number of requests during that window, they receive a `429 Too Many Requests` error.
- **Granularity**: Currently, rate limits are applied per route, per user.

## 📐 Configuration

| Parameter          | Description                             | Default   |
|--------------------|-----------------------------------------|-----------|
| `RATE_LIMIT`       | Max number of requests per time window  | `5`       |
| `RATE_LIMIT_WINDOW`| Time window for counting requests (sec) | `60`      |


## 🔒 Why It Matters

- **Security**: Prevents brute-force and denial-of-service attacks.
- **Cost Control**: Limits abuse from bots or unintended usage.
- **System Health**: Ensures fair use and keeps backend services responsive.

## 💻 Example in Code

```python
RATE_LIMIT = 5
RATE_LIMIT_WINDOW = 60  # seconds

request_log = {}

def is_rate_limited(client_id):
    now = time.time()
    window_start = now - RATE_LIMIT_WINDOW
    history = request_log.get(client_id, [])
    # Keep only recent timestamps
    recent = [ts for ts in history if ts > window_start]
    if len(recent) >= RATE_LIMIT:
        return True
    recent.append(now)
    request_log[client_id] = recent
    return False
```

## 🧪 Testing Rate Limiting

You can simulate abusive behavior in your unit tests by sending multiple requests in rapid succession and confirming that the 6th+ request is blocked.

Example:

```python
def test_rate_limit_triggered():
    for i in range(6):
        response = client.post("/validate", headers=headers)
        if i < 5:
            assert response.status_code == 200
        else:
            assert response.status_code == 429
```

## 📎 Related

- 🔐 [Firebase Authentication Integration](https://github.com/your-org/wiki/firebase-auth)
- 🤖 [AI-based Threat Detection](https://github.com/your-org/wiki/request-inspection)
- 🚑 [Health Check Endpoint](https://github.com/your-org/wiki/health-check)