# web

The web framework for [Ziro](https://github.com/ziro-language/Zi-Lang): route groups, middleware, static files, checked input, and protection against other sites and too many requests. It works on `Std.Http`, so handlers are plain functions from a `Request` to a `Response`.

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
    return app.listen("127.0.0.1", 8080);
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
    return Ok(res.withHeader("X-Frame-Options", "DENY"));
});
```

The first one added runs first. The app's run for every request, a group's for its own routes. `req.keep("user", id)` hands a value on to the handler, which reads it with `req.kept("user")`.

## Input

`Input::read<T>(req)` fills a class of yours from a form or a JSON body, `Input::query<T>(req)` from the query string.

- A field that can be null is optional; any other is required. A `bool` that was not sent is false.
- Rules: `@Length(min:, max:)`, `@Range(min, max)`, `@Email`, `@OneOf("a, b")`, `@Same("password")`. Each takes a `message:` of your own.
- `Input::readWith<T>(req, fn(T value, Invalid bad) { ... })` adds checks of your own, such as whether an address is taken.
- Only the fields of the class are read, so a request cannot set anything else.

What is wrong comes back as an `Invalid`, with a message for each field. With `try`, the client gets status 422 and `{"errors": {"email": "must be an email address"}}`. For a page, take it apart:

```zi
match (Input::read<SignUp>(req)) {
    Ok(data) => { return create(data); },
    Err(bad) => { return Ok(Response::html(signUpPage(bad)).withStatus(422)); },   // bad.of("email"), bad.input("email")
};
```

## Static files

`app.files("/assets", "public")` serves a folder. Browsers check each time whether their copy is still the newest; `maxAge: 31536000` lets them keep it a year, for files whose name changes with their content. Names that start with a dot (`.env`, `.git`) are never sent. Links inside the folder are followed, so do not put one there that leads to something private.

## Protection

**Other sites' forms: `new Csrf().middleware()`.** Forms need no hidden token: browsers say which site a request comes from, and requests from another site that change something get 403. A `GET` route must therefore never change anything.

**Other sites' scripts: `new Cors(["https://app.example.com"]).middleware()`**, on the app or on one group. Without it, scripts on other sites cannot read your answers.

**Too many requests: `RateLimit::perMinute(60).middleware()`**, also `perSecond` and `perHour`. Clients are told apart by address, or by what you choose with `.by(...)`. The counts live in the program's memory; `.countedBy(redis.limit)`, with the package `redis`, makes several servers count together.

Behind nginx or another proxy, call `app.behindProxy()`, or every visitor has the proxy's address.

## Permissions

It asks for `network`, to listen, and `files`, to read the folders you serve.

## Not here yet

Parts of files (`Range`, for seeking in a video), compression, and WebSockets. A file is read into memory to be sent.
