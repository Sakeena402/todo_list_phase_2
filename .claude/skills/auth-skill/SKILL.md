---
name: auth-skill
description: Handle secure user authentication flows including signup, signin, password hashing, JWT tokens, and Better Auth integration.
---

# Auth Skill

## Instructions

1. **Signup & Signin**
   - Collect user credentials (email/username and password)
   - Validate input formats (email, password strength)
   - Store credentials securely (hashed passwords)

2. **Password Hashing**
   - Use strong hashing algorithms (bcrypt, argon2)
   - Apply salt for each password
   - Never store plain-text passwords

3. **JWT Tokens**
   - Generate access and refresh tokens on signin
   - Set proper expiration and claims
   - Validate and rotate tokens securely
   - Handle token revocation when needed

4. **Better Auth Integration**
   - Integrate with external auth providers (OAuth2, Better Auth)
   - Validate tokens from providers
   - Map external user data to internal models
   - Handle login, signup, and account linking

## Best Practices
- Follow OWASP authentication guidelines
- Keep authentication logic isolated and modular
- Prefer explicit validation over implicit trust
- Ensure secure storage of secrets and tokens
- Handle errors without leaking sensitive info

## Example Usage
```python
# Signup
hashed_password = hash_password(user_input_password)
create_user(email=user_email, password=hashed_password)

# Signin
if verify_password(input_password, stored_hashed_password):
    access_token = generate_jwt(user_id)
    refresh_token = generate_refresh_jwt(user_id)

# Better Auth Integration
external_user = validate_better_auth_token(external_token)
link_or_create_user(external_user)
