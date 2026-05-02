**🔐 Spring Security & JWT Module**
This repository contains a specialized Spring Security Module designed for stateless authentication.
By utilizing JSON Web Tokens (JWT), this project moves away from traditional session-based security, 
making it ideal for scalable backend architectures.

**🛠️ Key Technical Features**
The authentication process is driven by three core components that work together to secure every request:
**1. JwtUtils**
This is the utility "engine" of the module.
Generation: It creates a secure token containing the username, issuance time, and expiration.
Validation: It verifies the token's integrity by checking the digital signature against a secret key.
Parsing: It extracts the "Subject" (username) from valid tokens to identify the user.

**2. AuthTokenFilter**
The "Gatekeeper" of your application.
Interception: It extends OncePerRequestFilter to intercept every incoming HTTP request.
Token Extraction: It looks for the "Authorization" header and extracts the Bearer token.
Context Setting: If the token is valid, it tells the SecurityContextHolder that the user is authenticated for the duration of that specific thread.

**3. AuthEntryPoint**
The "Alarm System" for unauthorized access.
Exception Handling: It implements AuthenticationEntryPoint to catch users trying to access protected routes without a valid token.
JSON Response: Instead of a generic error page, it returns a structured JSON object (401 Unauthorized) with details like the error message and the attempted path.

This module also includes a comprehensive use of Interfaces, Functional Interfaces, OOPS concepts that states fundamentals are base.
I had done research on different interfaces and the methods  used in this module, which helps to understand complex coding and concepts.


I am very thankful to @Faisal Memon - EmbarkX for uploading a detailed session on YouTube about SpringSecurity.
