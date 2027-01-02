# UsernamePasswordAuthenticationFilter

UsernamePasswordAuthenticationFilter is Spring Security's built-in filter or class for handling form-based logins - by default intercepting <i>POST/login</i>, reading username and password parameters, building a UsernamePasswordAuthenticationToken</i>, and handling it off to AuthenticationManager.

```java
public class UsernamePasswordAuthenticationFilter
extends AbstractAuthenticationProcessingFilter
```

- Login forms must present two parameters to this filter: a username and password

## It has two Contructors
```java
UsernamePasswordAuthenticationFilter()
 
UsernamePasswordAuthenticationFilter(AuthenticationManager authenticationManager)
```

## attemptAuthentication

```java
public Authentication attemptAuthentication(jakarta.servlet.http.HttpServletRequest request,
 jakarta.servlet.http.HttpServletResponse response)
        throws AuthenticationException
```

**Description copied from class: AbstractAuthenticationProcessingFilter**

Performs actual authentication.
The implementation should do one of the following:

Return a populated authentication token for the authenticated user, indicating successful authentication
Return null, indicating that the authentication process is still in progress. Before returning, the implementation should perform any additional work required to complete the process.
Throw an AuthenticationException if the authentication process fails
Overrides:
attemptAuthentication in class AbstractAuthenticationProcessingFilter
Parameters:
request - from which to extract parameters and perform the authentication
response - the response, which may be needed if the implementation has to do a redirect as part of a multi-stage authentication process (such as OIDC).
Returns:
the authenticated user token, or null if authentication is incomplete.
Throws:
AuthenticationException - if authentication fails.


## How It Fits in the Auth Flow

1. **Match request**: Extends AbstractAuthenticationProcessingFilter and triggers by default on POST /login (only active when form login or the filter is wired into the chain).
2. **Extract credentials**: attemptAuthentication reads username (trimmed) and password via obtainUsername and obtainPassword.
3. **Build token**: Creates an unauthenticated UsernamePasswordAuthenticationToken and attaches request details via setDetails.
4. **Authenticate**: Passes the token to AuthenticationManager (typically ProviderManager -> DaoAuthenticationProvider using UserDetailsService and PasswordEncoder).
5. **Finish up**: On success, AbstractAuthenticationProcessingFilter stores the result in the security context and invokes AuthenticationSuccessHandler; on failure, it invokes AuthenticationFailureHandler

## Defaults & Customization Hooks

| Aspect | Default | How to Change |
| --- | --- | --- |
| Endpoint & method | POST/login | Configure login processing URL/request mather or setPostOnly(false) |
| Username param | username | setUsernameParameter(...) or override obtainUsername |
| Password param | password | setPasswordParameter(...) or override obtainPassword |
| Request details | Servlet details | Override setDetails(...) in a subclass |



## Practical Gotchas

• JSON login bodies: Out of the box, it expects form parameters (request.getParameter), not a raw JSON request body—for JSON APIs, people usually extend AbstractAuthenticationProcessingFilter or pair a custom filter with their auth manager.

• Filter ordering: When placing custom filters relative to it in SecurityFilterChain, addFilterBefore(..., UsernamePasswordAuthenticationFilter.class) runs before credential parsing (good for IP checks or rate limits), whereas addFilterAfter runs after.

<a src="https://github.com/spring-projects/spring-security/blob/main/web/src/main/java/org/springframework/security/web/authentication/UsernamePasswordAuthenticationFilter.java">Spring Security GitHub source for UsernamePasswordAuthenticationFilter.</a>

The flow is:

![username-password-filter-flow](./images/usernamepasswordFilterFlow.png)

- filter creates an authentication token and passes it to the AuthenticationManager.

- **Important Distinction**

| Component | Responsibility |
| --- | --- |
| UsernamePasswordAuthenticationFilter | Reads login credentials and initiates authentication |
| AuthenticationManager  | Coordinates authentication |
| DaoAuthenticationProvider | Verifies credentials using user details and a password encoder |
| UserDetailsService | Loads the user, often from a database |
| PasswordEncoder | Verifies the submitted password against the stored encoded password |


**One important detail**: The default UsernamePasswordAuthenticationFilter expects a form-login request, usually POST /login, with parameters named username and password. If you create your own REST API endpoint, such as POST /auth/login with a JSON body, the default filter does not automatically extract credentials from that JSON. You typically implement your own login flow or configure an appropriate authentication mechanism.