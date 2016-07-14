# Adding `Route`s

Goro uses a unified `.Add` function for all method types, as opposed to functions like `.GET`, `.POST`, etc to make it easy to move your code around. Also, Goro does not attach any `Handler` assignments to the route in the `.Add` function. This allows for flexible assignment of functionality to routes and allows you to split your code up however you want to.

To add a route using it's path format:

```go
router.Add("GET", "/users/:id")
```

After that is done, you can attach your `http.Handler` or `http.HandlerFunc`. Goro uses plain old Go http handler types so it's safely interchangeable with plain old Go.

```go
router.Add("GET", "/users/:id").HandleFunc(myHandlerFunc)
```

You can also create `Route` objects and assign them separately if you prefer to set up your workflow that way.

```go
route := goro.NewRoute("GET", "/users/:id").HandleFunc(myHandlerFunc)
router.Use(route)
```

## Format options

Goro routes accept 3 types of path segments:

- *Fixed values* - These segments will be matched exactly. e.g.: `/users`.
- *Wildcard values / params* - These segments will accept any value during matching and be saved so you can access them later. They always start with a colon (**:**). e.g.: `/:id`.
- *Variables* - These segments will substitute a pre-defined variable value set by you using `router.SetStringVariable(..)`. Variables always start with a dollar sign (**$**). e.g.: `/$userIdPart`.

### Variables

Variables will be substituted exactly as they are defined so you can add multiple path segements into 1 variable if you like. They can also include wildcard segments. For example, if you define the following variable `$userIdPart = /users/:id`, then the definition `/$userIdPart` will result in a final path format value of `/users/:id`.

This in turn will be passed into the matcher and if wildcard values are found they will be assigned to params.


# Static files

Static files can be served using two different approaches:

1. The `AddStatic` or `AddStaticWithPrefix` functions on the `Router`
2. A catch-all route and serving the file manually

## AddStatic / AddStaticWithPrefix

## Catch-all static route
