# web

The web framework for [Ziro](https://github.com/ziro-language/Ziro): route groups, middleware, static files, checked input, and protection against other sites and too many requests. It works on `Std.Http`, so handlers are plain functions from a `Request` to a `Response`.

```
zi add web
```

```zi
import Web.{App, Csrf, Email, Group, Input, Length, Next, RateLimit};
import Std.Http.{Request, Response};

class SignUp {
    @Length(min: 2, max: 60) public string name = "";
    @Email public string email = "";
    public string? phone = null;
}

fn signUp(Request req): Result<Response> {
    SignUp data = try Input::read<SignUp>(req);
    return Ok(Response::text("Welcome, ${data.name}").withStatus(201));
}

fn onlyStaff(Request req, Next next): Result<Response> {
    if (req.header("X-Staff-Key") != "secret") return Ok(Response::status(403));
    req.keep("user", "staff");
    return next.run(req);
}

fn main(): Result<void> {
    App app = new App();
    app.use(new Csrf().middleware());
    app.use(RateLimit::perMinute(300).middleware());

    app.get("/", fn(Request req) => Ok(Response::html("<h1>Hello</h1>")));
    app.post("/sign-up", signUp);

    app.group("/staff", fn(Group staff) {
        staff.use(onlyStaff);
        staff.get("/users/:id", fn(Request req) => Ok(Response::text("${req.kept("user") ?? ""} sees ${req.param("id") ?? ""}")));
    });

    app.files("/assets", "public");
    return app.listen("127.0.0.1", 3123);
}
```

## Routes and groups

`get`, `post`, `put`, `patch`, `delete`, or `route(method, path, handler)` for any other. In a path, `:name` matches one part and `*name` at the end matches all that is left; `req.param("name")` reads them. A group gives its routes the same start of the path and the same middleware, and groups go inside groups.

`app.notFound(handler)` answers paths that no route has. `app.onError(handler)` makes the response when a handler returns `Err`; without it, a `NotFound` from the database gives 404 and any other error 500.

## Middleware

A function that gets the request and what comes `next`. It can change the request, stop it with a response of its own, or change the response on its way back:

```zi
app.use(fn(Request req, Next next) {
    Response res = try next.run(req);
    return res.withHeader("X-Frame-Options", "DENY");
});
```

The first one added runs first. The app's run for every request, a group's for its own routes. `req.keep("user", id)` hands a value on to the handler, which reads it with `req.kept("user")`.

## Input

`Input::read<T>(req)` fills a class of yours from a form or a JSON body, `Input::query<T>(req)` from the query string.

- A field that can be null is optional; any other is required. A `bool` that was not sent is false.
- Rules: `@Length(min:, max:)`, `@Range(min, max)`, `@Email`, `@OneOf("a, b")`, `@Same("password")`. Each takes a `message:` of your own.
- `Input::readWith<T>(req, fn(T value, Invalid errors) { ... })` adds checks of your own, such as whether an address is taken.
- Only the fields of the class are read, so a request cannot set anything else.

What is wrong comes back as an `Invalid`, with a message for each field. With `try`, the client gets status 422 and `{"errors": {"email": "must be an email address"}}`. For a page, take it apart:

```zi
match (Input::read<SignUp>(req)) {
    Ok(data) => { return create(data); },
    Err(e) => { return Ok(Response::html(signUpPage(e)).withStatus(422)); },   // e.of("email"), e.input("email")
};
```

## WebSockets

A WebSocket is a connection that stays open, so the server can send to the page without being asked:

```zi
Rooms rooms = new Rooms();

app.socket("/orders/:id", fn(WebSocket ws) {
    try rooms.join("order:" + (ws.request.param("id") ?? ""), ws);
    return ws.wait();
});

app.post("/orders/:id/ship", fn(Request req) {
    string id = req.param("id") ?? "";
    rooms.send("order:" + id, "shipped");
    return Response::redirect("/orders/" + id);
});
```

In the page: `new WebSocket("wss://" + location.host + "/orders/17").onmessage = e => alert(e.data)`.

The handler has the socket until it returns. `ws.wait()` is for one that only sends; to answer what the page sends, loop over `ws.receive()`, which gives `null` once the page is gone. `sendObject` and `receiveObject<T>` speak JSON.

Middleware runs before the connection opens, so a login check protects a socket like any other route, and `ws.request` has the cookies and what the middleware kept. Pages of other websites are refused; `allow: ["https://admin.example.com"]` lets one in. `compress: true` shrinks messages of 256 bytes and more.

`rooms.send` waits for nobody. A socket that falls more than 1 MB behind is disconnected, and one that does not answer a ping within 30 seconds is closed; `HttpLimits` has these numbers.

Rooms are in the program's memory. With several servers, `new Rooms().sharedBy(redis.relay)`, with the package `redis`, sends each message to the room on all of them.

nginx passes WebSockets on only when told to: `proxy_http_version 1.1;`, `proxy_set_header Upgrade $http_upgrade;`, `proxy_set_header Connection "upgrade";` and `proxy_set_header Host $host;`.

## Static files

`app.files("/assets", "public")` serves a folder. Browsers check each time whether their copy is still the newest; `maxAge: 31536000` lets them keep it a year, for files whose name changes with their content. Names that start with a dot (`.env`, `.git`) are never sent. Links inside the folder are followed, so do not put one there that leads to something private. Files go out from the disk piece by piece, so they may have any size, and a browser can ask for a part: videos can be wound forward, and a download that broke off goes on where it was.

## Compression

`app.compress();` sends pages, JSON, CSS and scripts compressed to browsers that read gzip, as all of them do. They take a third of the bytes or less, which visitors on slow connections notice most. Answers under 1000 bytes and pictures, which are compressed already, go out as they are.

Files of `app.files` are compressed at the first request and then sent from memory, up to 16 MB in all, until they change. An `ETag` of yours arrives with `W/` in front, since the bytes are others while the content is the same. `Cache-Control: no-transform` on an answer keeps it as it is. When nginx in front compresses already, leave the line out.

A visitor's page that another site asked for, with the visitor's cookies, goes out uncompressed: its size could tell that site what is on the page.

## Protection

**Other sites' forms: `new Csrf().middleware()`.** Forms need no hidden token: browsers say which site a request comes from, and requests from another site that change something get 403. A `GET` route must therefore never change anything.

**Other sites' scripts: `new Cors(["https://app.example.com"]).middleware()`**, on the app or on one group. Without it, scripts on other sites cannot read your answers.

**Too many requests: `RateLimit::perMinute(60).middleware()`**, also `perSecond` and `perHour`. Clients are told apart by address, or by what you choose with `.by(...)`. The counts live in the program's memory; `.countedBy(redis.limit)`, with the package `redis`, makes several servers count together.

Behind nginx or another proxy, call `app.behindProxy()`, or every visitor has the proxy's address.

## Time limits and the log

A request may take 30 seconds. After that the visitor gets a 503 and the handler is stopped: whatever it waits for gives an `Err`, a loop or function of yours that goes on is ended a second later, and `using` blocks close what they hold, so a transaction is rolled back. A route can have its own limit in seconds, 0 for none:

```zi
app.get("/report", report, timeout: 120);
```

`HTTP_TIMEOUT` in the environment, or `[http] timeout` in `zi.toml`, sets it for all of them. WebSockets and the time an upload takes to arrive do not count.

Memory can have a limit too, so that one request cannot take all of the server's. There is none until you set it, with `[http] memory = "64 MB"` in `zi.toml` or `HTTP_MEMORY`, or in megabytes for one route:

```zi
app.get("/export", export, memory: 256);
```

A request that holds more is stopped and the visitor gets a 503. What it made and dropped again does not count. It is measured now and then, so a request can go somewhat over.

Errors go to `Std.Log`, with the id of their request; `req.id()` gives it, for an error page. `app.logRequests()` adds a line for each request:

```
13:47:02 INFO  GET /orders 200 12 ms  request=8f3a51c0
```

## Permissions

It asks for `network`, to listen, and `files`, to read the folders you serve.

## Not here yet

Parts of files (`Range`, for seeking in a video), and compression of pages. A file is read into memory to be sent.
