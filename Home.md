# 🛡️ Data Sentinel — API Protection & Threat Detection System

**Welcome to Data Sentinel**  
Your first line of defense for APIs, powered by Firebase Authentication and smart request evaluation.

---

## 📖 Overview

**Data Sentinel** is a lightweight Python-based security API built with Flask. It helps protect your backend services by:

- ✅ Verifying user identity using **Firebase ID tokens**
- 🧠 Evaluating requests to detect suspicious behavior (AI-ready)
- 🔐 Blocking malicious or unauthorized access
- 🌐 Limiting request rates per IP to prevent abuse
- ⚙️ Easy integration with mobile apps like **React Native + Firebase**

---

## 🚀 Use Case

Designed for modern mobile and web apps that:
- Use **Firebase Authentication**
- Need to verify users before accepting sensitive requests
- Want a plug-and-play security layer between frontend and backend

**Example:**  
A React Native app sends a login action from Cape Town. Data Sentinel checks if the Firebase token is valid, ensures the IP hasn't exceeded allowed request limits, and then returns `"allowed"` or `"blocked"`.

---

## 🔧 How It Works

1. **User logs into your app (via Firebase)**  
2. The app sends a request to `/validate` with:
   - 🔐 Firebase ID Token (in the header)
   - 📦 Request Data (e.g., action type, device, location)

3. Data Sentinel:
   - Verifies the token
   - Checks the number of recent requests from the same IP (Rate Limiting)
   - Runs a request evaluation (currently placeholder AI)
   - Responds with a decision: `allowed` or `blocked`

---

## 🧪 Available Endpoints

| Method | Endpoint    | Description                                | Auth Required |
|--------|-------------|--------------------------------------------|----------------|
| POST   | `/validate` | Verifies token and checks for suspicious activity | ✅ Yes         |
| GET    | `/health`   | Returns status of the API (for testing)     | ❌ No          |

---

## 📦 Tech Stack

- **Flask** – Web framework
- **Firebase Admin SDK** – For verifying ID tokens
- **Python** – Core programming language
- **Flask-Limiter** – For IP-based rate limiting
- **Random AI Stub** – Placeholder for behavior modeling

---

## 🔐 Authentication

Data Sentinel uses **Firebase Authentication** (email, Google, etc.):

- Every API call must include an **Authorization** header:

