# Access Modifiers

TypeScript offers `public`, `protected`, and `private` to control who can touch a class member, and `readonly` to prevent reassignment. JavaScript has its own, truly private fields written with a `#`. The two kinds of privacy behave differently at runtime, and it is worth knowing which you are using.

```ts
class Account {
  // `public` is the default. Anyone can read and write.
  public owner: string;

  // `private` members are accessible only inside this class.
  private balance = 0;

  // `protected` members are accessible in this class and subclasses.
  protected history: string[] = [];

  // `readonly` can be set in the declaration or the constructor.
  readonly id: number;

  // `#secret` is a JavaScript private field: it is enforced by the
  // runtime and not by the compiler alone.
  #pin: string;

  constructor(owner: string, id: number, pin: string) {
    this.owner = owner;
    this.id = id;
    this.#pin = pin;
  }

  deposit(amount: number): void {
    this.balance += amount;
    this.history.push(`deposit ${amount}`);
  }

  check(pin: string): boolean {
    return pin === this.#pin;
  }

  getBalance(): number {
    return this.balance;
  }
}

const account = new Account("Ada", 1, "1234");
account.deposit(100);
console.log(account.owner, account.getBalance(), account.check("1234"));

// The compiler rejects outside access. (Writing `account.#pin` outside
// the class is not even valid JavaScript syntax, so it cannot be shown
// here, but the compiler reports it too.)
// @ts-expect-error Property 'balance' is private and only accessible within class 'Account'.
account.balance;
// @ts-expect-error Property 'history' is protected and only accessible within class 'Account' and its subclasses.
account.history;
// @ts-expect-error Cannot assign to 'id' because it is a read-only property.
account.id = 2;

// A subclass may use `protected` but not `private` members.
class Savings extends Account {
  log(): string[] {
    return this.history;
  }
  peek(): number {
    // @ts-expect-error Property 'balance' is private and only accessible within class 'Account'.
    return this.balance;
  }
}
console.log(new Savings("Grace", 2, "0000").log());

// The key difference: TypeScript's `private` is erased. At runtime
// the property is an ordinary property and can be reached by anyone
// who bypasses the compiler, for example through a cast or bracket
// notation. It is a promise between you and the compiler.
const sneaky = account as unknown as { balance: number };
console.log(sneaky.balance);

// A `#private` field is truly private, so no cast can reach it.
console.log("#pin" in account, Object.keys(account));

// Choose by what you need: `private` for convention and easy
// debugging, `#private` for real encapsulation at runtime, such
// as in libraries that must not leak internals.

// `#` also supports private methods and `in` checks.
class Token {
  #value: string;
  constructor(value: string) {
    this.#value = value;
  }
  #mask(): string {
    return "*".repeat(this.#value.length);
  }
  toString(): string {
    return this.#mask();
  }
  static isToken(candidate: unknown): candidate is Token {
    return typeof candidate === "object" && candidate !== null && #value in candidate;
  }
}
console.log(String(new Token("secret")), Token.isToken(new Token("x")), Token.isToken({}));
```

```console
$ node access-modifiers.ts
Ada 100 true
[]
100
false [ 'owner', 'balance', 'history', 'id' ]
****** true false
```

---

[← Previous: Classes](56-classes.md) · [Contents](../README.md) · [Next: Inheritance →](58-inheritance.md)
