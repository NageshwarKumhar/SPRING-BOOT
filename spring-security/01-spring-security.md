# Spring security

Spring security is a security framework for Spring applications that protects APIs and web applications by managing authentication, authorization, and other security protections.

# Spring security is versatile

Spring security can support the following:

1. Username/password authentication (form login)
2. JWT authentication
3. OAth2 and OpenID Connect (OIDC) integration.
4. Social login (Google, Git, Facebook, etc.)
5. LDAP authentication
6. Remember-Me authentication
7. Role based access control (RBAC)
8. Fine-grained permission expressions using SpEL
9. Concurrent session control (limit login sessions)
10. Sessio timeout and invalidation.
11. Built-in CSRF token generation and validation.
12. Cross-Origin Resource Sharing (CORS) headers.
13. X-Frame-Options for clickjacking protection
14. Custom authentication providers
15. Custom filters and filter chain

## 5 Major Concepts of spring security.

- Authentication
- Authorization
- Principal
- Granted Authority
- Roles

### Authentication means:  Verifying who the user is.
It checks whether the person trying to access the system is really a valid user.

Common types of Authentication:
- Password Authentication
- OTP Authentication
- Biometric Authentication
- Token Authentication

### Authorization means: What can you access
It checks, what resources authenticated user allowed to access.


### Authentication vs Authorization

| Feature | Authentication | Authorization |
| --- | --- | --- |
| Meaning | Verify identity | Verify permissions |
| Question | Who are you? | What can you do? |
| Example | Login with password | Access admin page |


## What is Sping Initializr
Spring Initializr is a tool that generates the starting structure of a Spring Boot project for you. Think of it as a project setup assistant

![spring-initializr](./images/spring-initializr.png)

go to https://start.spring.io/?utm_source=chatgpt.com and add these dependencies: spring security dependency, spring starter,spring web dependency, lombok, Spring data JPA

## 1. What happens when you add the dependency?

In your pom.xml, you add spring security dependency:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

```

When you start your Spring Boot application, Spring Boot detects Spring Security on the classpath and, under its default auto-configuration conditions, configures basic security for you.

This includes:
- Protecting application endpoints by default.
- Enabling HTTP Basic authentication and form-based login.
- Creating a default in-memory user for development.
- Generating a password for that user at startup.

You don't need to write a SecurityConfig class for this default behavior.

## 2. Where does the username and password come from?
- When you run the application, look at your console. You may see a message similar to this:

$$
\boxed{\text{Using generated security password: 8a1c...some-generated-value}}
$$

- The default username is usually: user

## 3. How does Spring Security use that password?

Suppose you request:

$$
\boxed{\text{http://localhost:8080/hello}}
$$

- Spring Security intercepts the request before it reaches your controller.
- If you're not authenticated, it asks you to log in or returns an authentication challenge, depending on how the request is made.

**A key detail**: the default in-memory user is configured when the relevant auto-configuration conditions are met. If you provide your own user configuration, Spring Boot can back off from creating its default user.

we can set our own username and password for testing purpose in `application.properties` file:

- spring.security.user.name=jonathan
- spring.security.user.password=12345678

## What happens when you submit a login form?

Imagine you enter:
- Username: jonathan
- Password: 12345678

Then flow goes like this: 

<img src="./images/login-flow-img.png" alt="Description" width="300" height="500">