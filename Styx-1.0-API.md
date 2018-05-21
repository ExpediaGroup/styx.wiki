# Background

The Styx API as in 0.7 release train was developed for a small internal audience. It was also an experimental "best guess" before any "real" plugins existed. 

Since then the audience has expanded and many new plugins have been implemented in different development teams. In the Styx core team we have received feedback and questions. We have made observations. We have identified areas of improvements in the 3rd party API. 

Based on our observations we are introducing a new API. It better decouples the API from aspects of Styx implementation. It makes the API safer and more convenient to use. It will be better for 3rd party consumption. 

The new API:

* Hides the `rx.Observale` behind a new `StyxObservable` interface. This is a significant improvement because the we will be able to change the underlying observable (stream) library without invalidating the styx API backwards compatibility. 

* The new `StyxObservable` interface is safer than the old `rx.Observable`. This is because `rx.Observable` is very *generic* reactive stream abstraction, but Styx has a very *specific* use case of processing live network data streams. Many `rx.Observable` operations are not useful, and others are outright dangerous in this context. The new `StyxObservable` only exposes meaningful and safe operators that are useful for network data processing.

* Adds new `FullHttpRequest` and `FullHttpResponse` types. Old 0.7 API supported streaming HTTP messages only. Although useful in the proxy interceptors, the streaming messages were a real pain pretty much everywhere else. The new full message variants are really convenient way of sending, receiving, and processing finite sized HTTP messages especially in unit tests, admin handlers, and pretty much everywhere outside of proxy interceptors.

* Removed leaked abstractions from Netty, Guava, etc.


# Plugin Migration

## Replace Netty Definitions

Replace Netty HTTP response status codes with Styx equivalents:

* from: `import static io.netty.handler.codec.http.HttpResponseStatus`
* to: `import static com.hotels.styx.api.messages.HttpResponseStatus`

Replace Netty HTTP method names with Styx equivalents:

* from: `import io.netty.handler.codec.http.HttpMethod`
* to: `import com.hotels.styx.api.messages.HttpMethod`

and

* from: `import static io.netty.handler.codec.http.HttpMethod.*`
* to: `import static com.hotels.styx.api.messages.HttpMethod.*`

## HTTP Message Builders

### New Import Locations

Static methods for building HTTP messages used to be part of the Builder class. To reduce line noise we have moved the builders up to the message class itself like so:

* from: `import static com.hotels.styx.api.HttpResponse.Builder.response`
* to: `import static com.hotels.styx.api.HttpResponse.response`

The relevant builders from the HttpRequest class have also been moved:

* from: 
```import static com.hotels.styx.api.HttpRequest.Builder.get
import static com.hotels.styx.api.HttpRequest.Builder.head
import static com.hotels.styx.api.HttpRequest.Builder.post
import static com.hotels.styx.api.HttpRequest.Builder.delete
import static com.hotels.styx.api.HttpRequest.Builder.put
import static com.hotels.styx.api.HttpRequest.Builder.patch
```
* to: `import static com.hotels.styx.api.HttpRequest.*`

### Http Message Constructors

```
private HttpRequest httpRequest = new HttpRequest.Builder(HttpMethod.GET).uri("www.google.com").build();
```

Now becomes:

```
private HttpRequest httpRequest = new HttpRequest.Builder(HttpMethod.GET, "www.google.com").build();
```


## Streaming vs Full HTTP messages

The new API will represent HTTP messages in two different flavours:

1. Streaming HTTP messages: `HttpRequest` and `HttpResponse`. 
2. Full HTTP messages: `FullHttpRequest`, `FullHttpResponse`.

The streaming and full variants are not interface compatible as per
[Liskov substitution principle](https://en.wikipedia.org/wiki/Liskov_substitution_principle) and therefore
they form two separate class hierarchies. However it is easy to convert between the two:

From a full to streaming:

```
// in FullHttpRequest:
HttpRequest toStreamingRequest()
```

```
// in FullHttpResponse:
HttpResponse toStreamingResponse()
```

From streaming message to full:

```
// in HttpRequest
StyxObservable<FullHttpRequest> toFullRequest(int maxContentBytes)
```

```
// in HttpResponse
StyxObservable<FullHttpResponse> toFullResponse(int maxContentBytes)
```


## Message Body Handling

In the spirit of streaming HTTP messages, the `HttpRequest` and `HttpResponse` 
content can *only* be set as `ByteBuf` stream. Therefore, the following builder methods
have been removed:

* `body(HttpMessage body)`
* `body(ByteBuf content)`
* `body(String content)`
* `body(byte[] content)`
* `body(ByteBuf content)`

The only way to set the content via the streaming message builders (`HttpRequest.Builder` or  ` `HttpResponse.Builder`) is 

* `body(StyxObservable<ByteBuf> content)`

This is to emphasise the streaming nature of the `HttpRequest` and `HttpResponse` messages.
Use the `FullHttpRequest` and `FullHttpResponse` classes to construct a HTTP message with 
full content. They have the following builder methods for the message body:

`body(String content, Charset charset)`
`body(String content, Charset charset, boolean setContentLength)`
`body(byte[] content, boolean setContentLength)`



### Setting Message Content

In 0.7 API you can:

```
 response(OK).body("Hello").build();
```

Now you must:

```
 response(OK).body(StyxObservable.of("Hello", UTF_8)).build()
```

That is, the content string must be wrapped inside of a StyxObservable and the character encoding must be explicitly specified.

The same effect can be achieved with FullHttpResponse abstraction:

```
  FullHttpResponse.response(OK)
      .body("Hello", UTF_8)
      .build()
      .toStreamingResponse();
```

### Aggregating Message Content

Previously it was necessary to use the response.decode method which returns a HttpResponse.DecodedResponse instance. Like so:

```
private ResponseWithBody doRequest(HttpRequest request) {
    return client.sendRequest(request)
            .flatMap(response -> response.decode(byteBuf -> byteBuf.toString(UTF_8), 0x100000))
            .map(ResponseWithBody::new)
            .toBlocking()
            .single();
}
  
protected static class ResponseWithBody {
    private final HttpResponse response;
    private final String body;
 
    private ResponseWithBody(HttpResponse.DecodedResponse<String> decodedResponse) {
        this.response = decodedResponse.responseBuilder().body(decodedResponse.body()).build();
        this.body = decodedResponse.body();
    }
 
    public HttpResponseStatus status() {
        return response.status();
    }
 
    public HttpResponse response() {
        return response;
    }
 
    public String body() {
        return body;
    }
}
```

With new full HTTP messages this is lots easier:

```
private FullHttpResponse doRequest(HttpRequest request) {
    return await(fromRxObservable(client.sendRequest(request))
            .flatMap(response -> response.toFullHttpResponse(0x100000))
            .asCompletableFuture());
}
```

Notes:
* The above example is from an unit test for a Styx plugin. Obviously you wouldn't block the thread in a Styx interceptor!
* `client.sendRequest` still returns an RX observable. It is converted to a `StyxObservable` with `StyxObservables.fromRxObservable` method. This is necessary because `toFullHttpResponse` returns a `StyxObservable` and it needs to be bound into client's response observable.
* A call to `asCompletableFuture` converts `StyxObservable<FullHttpResponse>` to a Java 8 `CompletableFuture<FullHttpResponse>`.
* A call to `await` blocks and waits for the result from `CompletableFuture<FullHttpResponse>`. 
It conveniently converts the checked exceptions from CompletableFuture.get() into RuntimeExceptions, so the doRequest method signature is not polluted.


## Admin Interface Handlers

1. The `HttpHandler.handle` now has a new argument `HttpInterceptor.Context` which needs to be added to each implementation as a second parameter. However, in most cases the parameter can be safely ignored.

2. Admin interface handlers now return a `StyxObservable` instead of `rx.Observable`. 


## The Original Request

The `response.request()` is removed. You need to capture the request object from the `intercept` closure. Also, we *might* provide the original request via HTTP context. But will do this only if there are some really compelling reasons to do so.