# 👤 GoRest JSON — API Test Collection

![Postman](https://img.shields.io/badge/Postman-Collection-orange?logo=postman)
![API](https://img.shields.io/badge/API-GoRest-blueviolet)
![Format](https://img.shields.io/badge/Format-JSON-yellow)
![Auth](https://img.shields.io/badge/Auth-Bearer%20Token-red)
![Tests](https://img.shields.io/badge/Tests-Automated-brightgreen)
![Status](https://img.shields.io/badge/Status-Active-success)

A complete **Postman API test collection** for the [GoRest Public API](https://gorest.co.in/) using **JSON format**. Covers the full user lifecycle — including **GET, POST, PUT, PATCH, and DELETE** — with automated assertions, API chaining, dynamic data generation, JSON schema validation, and negative test scenarios.

---

## 📄 Published Documentation

[![View Postman Docs](https://img.shields.io/badge/View%20API%20Docs-Postman-orange?logo=postman)](https://documenter.getpostman.com/view/43083326/2sBXiqFpFY)

---

## 📁 Project Structure

```
📦 GoRest_JSON_API_Tests
 ┣ 📄 GoRest_JSON_postman_collection.json   ← Postman Collection (import this)
 ┗ 📄 README.md                             ← You are here
```

---

## 🔄 Workflow Overview

The requests run **sequentially** as a fully chained end-to-end workflow:

```
Get_All_Users → Create_User → Get_Created_User → Update_User (PUT) → Update_User_Gender (PATCH) → Delete_User → Get_Deleted_User (404)
    (GET)           (POST)           (GET)               (PUT)                  (PATCH)               (DELETE)          (GET)
```

Each request automatically passes data to the next via **collection variables**.

---

## 📋 Test Cases Summary

| # | Request | Method | Description | Expected Status |
|---|---------|--------|-------------|-----------------|
| 1 | `Get_All_Users` | `GET` | Fetches all users, validates pagination headers | `200 OK` |
| 2 | `Create_User` | `POST` | Creates a new user with dynamic data | `201 Created` |
| 3 | `Get_Created_User` | `GET` | Retrieves the created user by `user_id` | `200 OK` |
| 4 | `Update_User_Email_And_Name` | `PUT` | Full update — name, email, gender, status | `200 OK` |
| 5 | `Update_User_Gender` | `PATCH` | Partial update — gender field only | `200 OK` |
| 6 | `Delete_User` | `DELETE` | Deletes the user, cleans up variables | `204 No Content` |
| 7 | `Get_Deleted_User` | `GET` | Verifies deleted user returns not found | `404 Not Found` |

---

## ✅ Assertions per Request

### 1. Get_All_Users (GET)
- Status code is `200`
- Response body is a JSON **array**
- Array contains more than one user
- Pagination header `x-pagination-limit` is present and greater than `0`
- Pagination header `x-pagination-page` is present and greater than `0`
- Pagination header `x-pagination-pages` is present and greater than `0`
- Pagination header `x-pagination-total` is present and greater than `0`
- Response array length does not exceed `x-pagination-limit`
- Stores `total_user` from pagination headers

### 2. Create_User (POST)
- Status code is `201`
- Status message is `Created`
- `Content-Type` header is `application/json; charset=utf-8`
- `Content-Length` header is present
- Stores `user_id`, `user_name`, `user_email`, `gender` as collection variables

### 3. Get_Created_User (GET)
- Status code is `200`
- Status message is `OK`
- Response size is below `2KB`
- `id` matches stored `user_id`
- `name` matches stored `user_name`
- `email` matches stored `user_email`
- `gender` matches stored `gender`
- `status` is `"active"`
- JSON schema validation passes

### 4. Update_User_Email_And_Name (PUT — Full Update)
- Status code is `200`
- Status message is `OK`
- Response size is below `2KB`
- Updated `email` matches newly generated value
- Updated `name` matches newly generated value
- `id` in response matches stored `user_id`

### 5. Update_User_Gender (PATCH — Partial Update)
- Status code is `200`
- Status message is `OK`
- `gender` field is updated to the sent value
- `name` and `email` remain **unchanged** (data integrity check)
- `id` in response matches stored `user_id`

### 6. Delete_User (DELETE)
- Status code is `204`
- Status message is `No Content`
- Cleans up: `user_email`, `gender`, `user_name`, `total_user` variables

### 7. Get_Deleted_User (GET — Negative Test)
- Status code is `404`
- Status message is `Not Found`
- Response body contains `"Resource not found"` message

---

## 🌐 Collection-Level Tests (Run on Every Request)
- ⏱️ Response time is below `2000ms`

---

## 🔐 Authentication

This collection uses **Bearer Token** authentication at the collection level.

| Detail | Value |
|--------|-------|
| Auth Type | Bearer Token |
| Variable | `{{Token}}` |

### How to get your token:
1. Sign up at [gorest.co.in](https://gorest.co.in/)
2. Go to your profile → copy your **Access Token**
3. Set it as the `Token` collection variable in Postman

---

## 🔧 Variables Used

| Variable | Scope | Description |
|----------|-------|-------------|
| `base_URI` | Collection | Base URL of the GoRest API |
| `Token` | Collection | Bearer token for authentication |
| `user_id` | Collection | Created user's ID (set after POST) |
| `user_name` | Collection | Randomly generated user name |
| `user_email` | Collection | Randomly generated email address |
| `gender` | Collection | Randomly assigned `male` or `female` |
| `total_user` | Collection | Total user count from pagination headers |

---

## 🚀 How to Import & Run

### Option 1 — Import into Postman (UI)

1. Clone or download this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   ```

2. Open **Postman** → Click **Import** → Select `GoRest_JSON_postman_collection.json`

3. Set the collection variables:

   | Variable | Value |
   |----------|-------|
   | `base_URI` | `https://gorest.co.in/public/v2` |
   | `Token` | `your_gorest_token_here` |

4. Open **Collection Runner** → Select `GoRest_JSON` → Click **Run**

---

### Option 2 — Run via Newman (CLI)

**Install Newman:**
```bash
npm install -g newman
```

**Run the collection:**
```bash
newman run GoRest_JSON_postman_collection.json \
  --env-var "base_URI=https://gorest.co.in/public/v2" \
  --env-var "Token=your_gorest_token_here"
```

**Run with HTML report:**
```bash
npm install -g newman-reporter-htmlextra

newman run GoRest_JSON_postman_collection.json \
  --env-var "base_URI=https://gorest.co.in/public/v2" \
  --env-var "Token=your_gorest_token_here" \
  -r htmlextra --reporter-htmlextra-export ./results/report.html
```

---

## 📦 Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| [Postman](https://www.postman.com/downloads/) | v10+ | Running collection via UI |
| [Newman](https://www.npmjs.com/package/newman) | v6+ | Running collection via CLI |
| [Node.js](https://nodejs.org/) | v16+ | Required for Newman |
| [GoRest Account](https://gorest.co.in/) | — | Required for Bearer Token |

---

## 📡 API Reference

| Detail | Value |
|--------|-------|
| **Base API** | [GoRest Public API](https://gorest.co.in/) |
| **Base URL** | `https://gorest.co.in/public/v2` |
| **Resource** | `/users` |
| **Format** | JSON (`application/json`) |
| **Auth** | Bearer Token |

---

## 📊 Sample Responses

### GET /users — 200 OK
```json
[
  {
    "id": 8426873,
    "name": "13eirb9r7j",
    "email": "91jts0fxsil@gmail.com",
    "gender": "female",
    "status": "active"
  }
]
```

### POST /users — 201 Created
```json
{
  "id": 8426904,
  "name": "enzlsnz71zc",
  "email": "l0zluil30e@gmail.com",
  "gender": "male",
  "status": "active"
}
```

### PATCH /users/:id — 200 OK (Partial Update)
```json
{
  "gender": "female",
  "id": 8426904,
  "name": "21e18t1cyz5",
  "email": "32rzarpsulm@gmail.com",
  "status": "active"
}
```

### DELETE /users/:id — 204 No Content
```
(empty body)
```

### GET /users/:id — 404 Not Found
```json
{
  "message": "Resource not found"
}
```

---

## 🚀 Key Highlights

- Full end-to-end user lifecycle testing
- Covers both **PUT** (full update) and **PATCH** (partial update)
- Dynamic test data generation using JavaScript
- Pagination header validation
- JSON schema validation on GET response
- Data integrity checks (unchanged fields after PATCH)
- Negative test scenario (404 after deletion)
- Clean variable management with proper teardown

---

## 📌 Future Enhancements

- [ ] Add negative test cases for invalid inputs (missing fields, wrong types)
- [ ] Integrate with GitHub Actions CI/CD
- [ ] Add environment files for staging/production
- [ ] Enhance schema validations with stricter rules
- [ ] Add Newman HTML report generation

---

## 👤 Author

**Rupesh Kammili**
- GitHub: [@RupeshKammili2003](https://github.com/RupeshKammili2003)

