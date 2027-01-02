# Spirng security Architecture

![architecture-main](./images/architecture-main.png)

![spring-architecture](./images/architecture.png)

## 1. What is a Filter?
A Filter is just a Java class that can intercept requests before they reach your controller.

```java
public class MyFilter implements Filter {

@Override
public void doFilter(
ServletRequest request,
ServletResponse response,
FilterChain chain)
throwsIOException,ServletException {

System.out.println("Request intercepted");

chain.doFilter(request,response);

System.out.println("Response intercepted");
    }
}

```

When a request comes:

 Request -> MyFilter -> Controller

User: 
- Logging
- Authentication
- Authorization
- CORS
- Rate Limiting

## 2. What is Filter Chain?
A single filter is rarely enough.

Usually there are many filters:

Request -> Filter 1 -> Filter 2 -> ... -> Filter n -> Controller

**The object that allows filters to call the next filter is called FilterChain.**

```java
 chain.doFilter(request,response);
```
means:

> "I'm done. Pass the request to the next filter."
>
Without it, the request stops there.

## 3. What is SecurityFilterChain?

Spring Security groups security filters together.

for example:

JWT Filter -> UsernamePasswordAuthenticationFilter -> Authorized Filter

This group is called a **SecurityFilterChain**.

In modern Spring Security:

```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity http)
throws Exception {

http
.authorizeHttpRequests(auth ->
auth.anyRequest().authenticated()
        );

return http.build();
}
```

This bean defines: 

Which security filters
+
In what order
+
For which URLs

## 4. What is FilterChainProxy?

- The central Spring Security filter that selects and executes the correct SecurityFilterChain.

Imagine you have different rules:

/api/**      -> JWT authentication

/admin/**    -> Admin authentication

/public/**   -> No authentication


**Spring may create multiple SecurityFilterChains:**

SecurityFilterChain #1

SecurityFilterChain #2

SecurityFilterChain #3

Now Spring needs something that decides :-

Which SecurityFilterChain should handle this request?
That's the job of FilterChainProxy.
<pre>
Request
   |
   v
FilterChainProxy
   |
   +----> SecurityFilterChain #1
   |
   +----> SecurityFilterChain #2
   |
   +----> SecurityFilterChain #3
</pre>

Think of it as a manager

## 5. What is DelegatingFilterProxy?
- A bridge between the Servlet container (Tomcat) and Spring-managed security filters.
- Tomcat only understands normal Servlet Filters.
- Tomcat does not know about Spring beans.
- But Spring Security filters are Spring-managed beans.

So Spring creates a bridge:
<pre>
Tomcat
   |
   v
DelegatingFilterProxy
   |
   v
Spring Bean
(FilterChainProxy)
</pre>

DelegatingFilterProxy simply says:

<pre>
"Tomcat gave me a request. I'll forward it to the Spring bean called FilterChainProxy."
</pre>

# Complete Flow

Suppose you send:
<pre>
GET /api/users
</pre>

<pre>
Request
   |
   v
Tomcat
   |
   v
DelegatingFilterProxy
   |
   v
FilterChainProxy
   |
   v
SecurityFilterChain
   |
   v
JwtAuthenticationFilter
   |
   v
AuthorizationFilter
   |
   v
Controller
</pre>

![spring-security-full-image](./images/spring-security-architecture-full.png)