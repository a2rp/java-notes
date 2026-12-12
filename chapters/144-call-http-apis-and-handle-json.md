# 144 - Call HTTP APIs and Handle JSON

**Course section:** Section 22 - Applied Java development

**Prerequisites:** Chapter 143 - Connect Java to Databases with JDBC

**Core idea:** Build HTTP requests with Java's HTTP client, handle responses and status codes, and use a JSON library to read structured data.

| [Previous: Connect Java to Databases with JDBC](143-connect-java-to-databases-with-jdbc.md) | [All chapters](../README.md) | [Next: Log and Document Java Programs](145-log-and-document-java-programs.md) |
| --- | :---: | ---: |

## Build an HTTP request

Java 11 and later include `java.net.http`. Create an `HttpClient`, then build an `HttpRequest` with a URI, timeout, headers, and method. A GET request reads a resource. A POST request commonly sends data in its body.

```java
import java.net.URI;
import java.net.http.HttpRequest;
import java.time.Duration;

HttpRequest request = HttpRequest.newBuilder()
    .uri(URI.create("https://api.example.test/items"))
    .timeout(Duration.ofSeconds(5))
    .header("Accept", "application/json")
    .GET()
    .build();
```

For POST, use `.POST(HttpRequest.BodyPublishers.ofString(json))` and set `Content-Type` to `application/json`. Never put private API keys in source code or public repositories. Load secrets from a protected environment or secret store.

## Send the request and inspect the response

Use `client.send(request, BodyHandlers.ofString())` for a blocking request. The result includes a status code, headers, and body. A successful HTTP exchange can still return an error status, so check the status before treating the body as expected data.

```java
HttpResponse<String> response = client.send(
    request,
    HttpResponse.BodyHandlers.ofString()
);

if (response.statusCode() >= 200 && response.statusCode() < 300) {
    System.out.println(response.body());
} else {
    System.err.println("Request failed with status " + response.statusCode());
}
```

`send` can throw `IOException` or `InterruptedException`. Handle I/O failures and restore the interrupted status when appropriate. For non-blocking work, `sendAsync` returns a `CompletableFuture`.

## Parse JSON with a library

The JDK HTTP client does not parse JSON. Add a library such as Jackson or Gson to the project, then map JSON into a record or class. For example, Jackson can deserialize `{"id":7,"name":"Notebook"}` into a matching `Item` type. Validate external data and account for missing or unexpected fields. Do not parse nested JSON with ad hoc string splitting.

## Solved review questions

1. **Which JDK package contains the built-in HTTP client?**

   `java.net.http`.

2. **Does a completed HTTP request always mean the server succeeded?**

   No. Check the response status code; server errors and not-found responses are still completed exchanges.

3. **Does Java's HTTP client include a JSON parser?**

   No. Use a JSON library such as Jackson or Gson.

## Solved exercises

1. **Add a five-second timeout to a request.**

   Use `.timeout(Duration.ofSeconds(5))` while building the request.

2. **Set a JSON response preference.**

   Add `.header("Accept", "application/json")`.

3. **Name two checked exceptions from blocking `send`.**

   `IOException` and `InterruptedException`.

## Solved coding challenge

Build a GET request for an example endpoint and verify its method and `Accept` header without making a network call.

```java
import java.net.URI;
import java.net.http.HttpRequest;
import java.time.Duration;

class BuildApiRequest {
    public static void main(String[] args) {
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create("https://api.example.test/items"))
            .timeout(Duration.ofSeconds(5))
            .header("Accept", "application/json")
            .GET()
            .build();

        String accept = request.headers().firstValue("Accept").orElseThrow();
        if (!request.method().equals("GET") || !accept.equals("application/json")) {
            throw new AssertionError("Request was not configured correctly");
        }
        System.out.println("Ready to request " + request.uri());
    }
}
```

| [Previous: Connect Java to Databases with JDBC](143-connect-java-to-databases-with-jdbc.md) | [All chapters](../README.md) | [Next: Log and Document Java Programs](145-log-and-document-java-programs.md) |
| --- | :---: | ---: |
## References

- [HttpClient API](https://docs.oracle.com/en/java/javase/25/docs/api/java.net.http/java/net/http/HttpClient.html)
