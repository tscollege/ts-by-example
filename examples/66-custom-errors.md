# Custom Errors

Subclassing `Error` gives your errors their own identity. Callers can tell them apart with `instanceof`, read extra fields such as a status code, and you keep the message and stack trace for free.

```ts
// A base class for errors in our application.
class AppError extends Error {
  constructor(message: string, options?: ErrorOptions) {
    super(message, options);
    // Set the name so that `toString()` and stack traces show it.
    this.name = new.target.name;
  }
}

// Subclasses add the data that is specific to each kind of failure.
class NotFoundError extends AppError {
  readonly resource: string;
  readonly id: number;

  constructor(resource: string, id: number) {
    super(`${resource} ${id} not found`);
    this.resource = resource;
    this.id = id;
  }
}

class ValidationError extends AppError {
  readonly field: string;

  constructor(field: string, reason: string) {
    super(`invalid ${field}: ${reason}`);
    this.field = field;
  }
}

class HttpError extends AppError {
  readonly status: number;

  constructor(status: number, message: string, options?: ErrorOptions) {
    super(message, options);
    this.status = status;
  }
}

function findUser(id: number): { id: number; name: string } {
  if (id !== 1) throw new NotFoundError("user", id);
  return { id, name: "Ada" };
}

function createUser(name: string): void {
  if (name.length < 3) throw new ValidationError("name", "must have at least 3 characters");
}

// `instanceof` picks the right handling and narrows the type, which
// exposes the extra fields.
function handle(action: () => unknown): string {
  try {
    action();
    return "ok";
  } catch (error) {
    if (error instanceof NotFoundError) {
      return `404: ${error.resource} #${error.id}`;
    }
    if (error instanceof ValidationError) {
      return `400: ${error.field}`;
    }
    if (error instanceof AppError) {
      return `app error: ${error.message}`;
    }
    throw error; // not ours, let it propagate
  }
}

console.log(handle(() => findUser(1)));
console.log(handle(() => findUser(2)));
console.log(handle(() => createUser("Al")));
console.log(handle(() => {
  throw new HttpError(503, "upstream down");
}));

// The name, the message, and the string form.
const error = new NotFoundError("order", 9);
console.log(error.name, "|", error.message, "|", String(error));
console.log(error instanceof NotFoundError, error instanceof AppError, error instanceof Error);

// The `cause` option chains an underlying error.
const wrapped = new HttpError(500, "request failed", { cause: new Error("socket closed") });
console.log(wrapped.status, wrapped.cause instanceof Error ? wrapped.cause.message : "?");

// Errors serialize poorly with `JSON.stringify`, because `message`
// and `name` are not enumerable. Provide a `toJSON` when you need one.
console.log(JSON.stringify(new Error("lost")));

class ApiError extends AppError {
  toJSON() {
    return { name: this.name, message: this.message };
  }
}
console.log(JSON.stringify(new ApiError("shown")));

// A type guard for errors by their shape works across module
// boundaries where `instanceof` may not.
function hasStatus(error: unknown): error is { status: number } {
  return typeof error === "object" && error !== null && "status" in error && typeof error.status === "number";
}
console.log(hasStatus(wrapped), hasStatus(new Error("x")));
```

```console
$ node custom-errors.ts
ok
404: user #2
400: name
app error: upstream down
NotFoundError | order 9 not found | NotFoundError: order 9 not found
true true true
500 socket closed
{}
{"name":"ApiError","message":"shown"}
true false
```

---

[← Previous: Errors](65-errors.md) · [Contents](../README.md) · [Next: Result Types →](67-result-types.md)
