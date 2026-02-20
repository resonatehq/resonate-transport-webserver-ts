# @resonatehq/webserver

`@resonatehq/webserver` is a transport binding for the [Resonate](https://github.com/resonatehq/resonate) TypeScript SDK that exposes an embedded HTTP server, letting you run Resonate workers without a separate Resonate Server process — just the Resonate CLI.

## Installation

```bash
npm install @resonatehq/webserver
```

## Usage

Pass a `Webserver` transport instance when constructing `Resonate`, then start your application:

```ts
import { type Context, Resonate } from "@resonatehq/sdk";
import { Webserver } from "@resonatehq/webserver";

const transport = new Webserver();
transport.start();

const resonate = new Resonate({ transport });

resonate.register("fib", function* fib(ctx: Context, n: number): Generator {
  if (n <= 1) return n;
  const a = yield* ctx.rpc(fib, n - 1);
  const b = yield* ctx.rpc(fib, n - 2);
  return a + b;
});
```

Install the Resonate CLI:

```bash
brew install resonatehq/tap/resonate
```

You can also download the [latest release](https://github.com/resonatehq/resonate/releases/latest).

Start your application:

```bash
npx ts-node app.ts
```

Invoke a function via the CLI:

```bash
resonate invoke fib.5 --func fib --arg 5
```

Check the result:

```bash
resonate promises get fib.5
```

## Examples

- [Load Balancing with Webserver Transport](https://github.com/resonatehq-examples/example-load-balancing-ts)
- [Countdown with Webserver Transport](https://github.com/resonatehq-examples/example-countdown-web-ts)

## Documentation

Full documentation: [docs.resonatehq.io](https://docs.resonatehq.io)
