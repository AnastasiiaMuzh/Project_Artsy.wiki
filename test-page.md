### Forbidden (403) - Authorization Required

All endpoints that require proper authorization.

#### Scenarios:
- Endpoints that require authentication, and the current user does not have the correct role(s) or permission(s).

---

### **Request**
- **Endpoints**: Endpoints that require proper authorization.

---

### **Error Response**
- **Description**: The request is forbidden due to insufficient authorization.

#### **Status Code**:
- `403`

#### **Headers**:
```http
Content-Type: application/json