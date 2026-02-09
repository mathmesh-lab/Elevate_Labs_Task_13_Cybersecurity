# Secure API Testing & Authorization Validation – Task 13

# Objective
The objective of this task is to test REST APIs for authentication, authorization, and common security misconfigurations using Postman. The task focuses on identifying access control flaws, improper authentication handling, and input validation issues by simulating real-world attack scenarios.

# Tools Used
- **Primary Tool:** Postman  
- **Alternative Tools (Not Used):** cURL, Insomnia  
- **Target API:** Reqres Public API (https://reqres.in)

# APIs Tested
- **POST** `/api/login`
- **GET** `/api/users/{id}`

# Tests Performed

# Authentication Testing
- Sent login requests using valid and invalid credentials.
- Verified API behavior for incorrect credentials.

**Result:**  
Invalid credentials were correctly rejected with `403 Forbidden`.

# Authorization Testing
- Removed authentication headers and attempted to access protected resources.
- Verified whether unauthenticated access was allowed.

**Result:**  
Unauthorized access was blocked.

# Broken Object Level Authorization (BOLA)
- Modified user IDs in the API endpoint to test access to unauthorized resources.

**Result:**  
API did not expose unauthorized user data.

# Input Validation Testing
- Sent malformed and unexpected data types in request body.

**Result:**  
API handled invalid inputs safely without crashing.

### 5️⃣ Rate Limiting Check
- Sent multiple rapid requests to the API endpoint.

**Result:**  
Rate limiting was not enforced (expected for demo API).

# HTTP Status Codes Observed
- `200 OK`
- `400 Bad Request`
- `403 Forbidden`

# Vulnerabilities & OWASP API Mapping

| Test Area | Observation | OWASP API Risk |
|---------|------------|---------------|
| Authentication | Invalid login blocked | API2 – Broken Authentication |
| Authorization | Unauthorized access denied | API1 – Broken Object Level Authorization |
| Input Validation | Handled safely | API8 – Injection |
| Rate Limiting | Not enforced | API4 – Lack of Resources & Rate Limiting |

# Repository Contents
- Postman request configurations
- Screenshots of request & response
- README.md (this file)

# Final Outcome
This task improved my understanding of:
- REST API security testing
- Authentication & authorization mechanisms
- Identifying OWASP API security risks
- Using Postman for security validation

# Conclusion
The tested API follows proper authentication and authorization controls. No critical security vulnerabilities were identified, though rate limiting was not enforced, which is acceptable for a demo API.

