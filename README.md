# Abla NATS

A Core NATS client written in [Abla](https://github.com/AndreBaltazar8/ablac).
It speaks the NATS text protocol over Abla's bounded TCP transport without a C
client library or sidecar.

## Features

- authenticated reusable connections using tokens or username/password;
- `PUB`, `SUB`, queue subscriptions, `UNSUB`, `PING`, and `PONG`;
- synchronous request/reply with generated inboxes;
- ordinary `MSG` and header-bearing `HMSG` payloads;
- server `PING` handling while waiting for application messages;
- bounded connection, line, header, and payload reads;
- subject validation and JSON-safe `CONNECT` generation;
- Docker/Icy service-name resolution;
- environment and secret-file configuration; and
- a nonblocking client for event loops (`src/async.ab`): poller-driven
  connect, optional TLS (verified, upgraded when the server's INFO requires it
  or `tls://`), hostnames resolved without blocking (`abla/dns/async`),
  reconnects across a server list with subscriptions replayed, publishes
  buffered while disconnected, delivery limits, and pings.

## Start

With [Abla](https://abla.dev) installed, make a project and add the package:

```sh
ablac new my-app
cd my-app
ablac package add AndreBaltazar8/abla-nats
```

The client opens sockets itself, so Abla asks you to approve its native code. Review it
(`.abla/packages/abla-nats/source`), then add this to `abla.toml`:

```toml
[dependencyCompileCapabilities]
abla-nats = ["trusted.native"]
```

Replace `src/main.ab` with this program, which hears its own message:

```abla
import github("AndreBaltazar8/abla-nats")
import "abla/io"

fun main: int {
    val nats = natsClient(natsConfigFromEnvironment())
    val sid = nats.subscribe("orders.created")
    nats.publish("orders.created", "order 1")
    val message = nats.nextMessage()
    nats.unsubscribe(sid)
    nats.close()
    if (!message.succeeded()) {
        eprintln("nats: ${message.error}")
        return 1
    }
    println("${message.subject}: ${message.payload}")
    0
}
```

Without a server at hand, start one with Docker, then run the program:

```sh
docker run -d --rm --name my-app-nats -p 127.0.0.1:4222:4222 nats:2-alpine
ablac run        # orders.created: order 1
```

In a checkout beside this one, import the source directly:
`import "../../abla-nats/src/nats.ab"`.

## Async client

For a service loop that must never block, use the async client:

```abla
import github("AndreBaltazar8/abla-nats/async")
import "abla/io"

fun main: int {
    var nats = natsAsyncClient(NatsAsyncOptions(["nats.internal:4222"], token = "secret"))
    val sid = nats.subscribe("orders.>")
    nats.publish("orders.created", "{}")
    while (true) {
        nats.step(50)
        for (message in nats.takeMessages()) println(message.payload)
        for (event in nats.takeEvents()) println("${event.kind}: ${event.detail}")
    }
    0
}
```

## Request and reply

The blocking client publishes and asks on the same connection. `response.payload` is
the answer, once `response.succeeded()`:

```abla
val published = nats.publish("orders.created", payload)
val response = nats.request("inventory.reserve", payload)
```

## Configuration

- `NATS_HOST` (default `127.0.0.1`)
- `NATS_PORT` (default `4222`)
- `NATS_NAME` (default `abla`)
- `NATS_TOKEN` or `NATS_TOKEN_FILE`
- `NATS_USERNAME`
- `NATS_PASSWORD` or `NATS_PASSWORD_FILE`
- `NATS_CONNECT_TIMEOUT_MS` (default `3000`)
- `NATS_READ_TIMEOUT_MS` (default `5000`)

In Icy, expose those values on the application service and point `NATS_HOST`
at the NATS service name on the shared deployment network. No localhost port
publishing is required between the services.

## Testing

With a compiler checkout in `../ablac`, `make check` runs deterministic protocol fixtures. `make test` additionally
starts a temporary `nats:2-alpine` server and verifies authentication,
publish/subscribe, protocol flushing, and a complete request/reply exchange;
for the async client it also restarts the server mid-run (reconnect), runs a
TLS server with a throwaway CA (verification passes, a wrong CA is refused),
and checks that a lookup against a nameserver that never answers leaves
`step(0)` nonblocking and then times out.

## Scope

This is a Core NATS client on the direct Linux TCP backend. The blocking
client is plain TCP; the async client adds TLS, reconnect server pools, and
nonblocking dispatch. NKeys/JWT and JetStream management are future layers. The parser already preserves headers and binary payloads for
those additions.

Licensed under the Mozilla Public License 2.0.
