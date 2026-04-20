## Blind SQL Injection

When the database doesn't return any error messages, we call this "blind SQL injection." The solution is to use conditional responses (true or false) to infer information.

## Laboratory

**Objective:** Exploit blind SQL injection to find the administrator's password

**Procedure:**

1. Intercept the request after selecting a category
2. Identify the injection point and test with conditional responses:
   - `' AND '1'='1` → True condition (returns normal response)
   - `' AND '1'='2` → False condition (returns different response)
3. Use binary search to extract the password character by character:
   ```sql
   ' AND SUBSTRING((SELECT password FROM users LIMIT 1),1,1)='a' --
   ```
4. Automate this with Burp Suite Intruder to speed up the process
5. Once the password is extracted, log in with the administrator account 
