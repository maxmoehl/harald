# Motivation

This application was developed in the context of [Cloud
Foundry](https://github.com/cloudfoundry), and more specifically the route
integrity feature that prevents mis-routing of requests due to stale routes.

It was built to fulfill the initial requirements imposed by the route-integrity
feature and to improve on the current solution.

## Background

To prevent request from being routed to endpoints that have become stale, each
app presents a TLS certificate that contains the instance ID. If the ID does not
match what [gorouter](https://github.com/cloudfoundry/gorouter) expects, it
knows that the route is stale or otherwise wrong, and it should not send any
data. Since the applications are unaware of this feature and the deployment
should not include the complexities that come with TLS and certificate
management a side-car is added to every application:
[envoy](https://www.envoyproxy.io).

This solves the following issues:

- Routing requests to wrong apps due to stale routes does no longer happen.
- Application should not know about the TLS termination happening in front of
  them.
- Traffic should be encrypted.
- An attacker should not be able to send traffic to applications (this is solved
  by configuring enovy with required mTLS).

## Problem Statement

This introduces one new issue: envoy will accept every connection as long as it
is running. If the application is unable to accept connections, envoy will still
accept the connection from gorouter, attempt to connect to the app and simply
close the connection with gorouter if it can't talk to the app. Gorouter can
only see the EOF that results from envoy closing the connection but does not
know what happened.

This impacts the retry mechanism of gorouter. It can only retry requests if the
request is either idempotent (and can be repeated without side effects) or no
data has yet been transmitted to the application. If envoy accepts the
connection, gorouter will aggressively send data from the request to keep
latencies low, however, if envoy closes the connection after initial data has
been sent, we can't retry the non-idempotent requests and have to return a `502
- Bad Gateway`.  This might sound like an edge-case, but once Cloud Foundry
environments reach a certain scale such issues appear quite often.

## Other Solutions

The [executor](https://github.com/cloudfoundry/executor) tries its best to keep
enovy from accepting connections if the app is known to be unhealthy. This is
achieved by replacing the certificate of envoy with an invalid certificate,
causing the TLS handshake from gorouter to fail. In this case no data has been
sent because we never got a valid connection and the request can always be
retried.

The [net/http/httptrace](https://pkg.go.dev/net/http/httptrace) was introduced
to gorouter to get detailed information about how far the request got. This
provided the insights we needed to understand that gorouter sends data very
quickly even if envoy immediately closes the connection again.

## harald

What we need is a health check that the app does not need to be aware of
(because that would be a major breaking change and could cause side effects).
This health check needs to be executed immediately before the request is sent
through.  The existing health checks do not fulfill these criteria and (from
what we found) envoy doesn't support such functionality either.

Harald takes a different approach. Instead of having some kind of health check,
it uses the connection itself to check if the application is alive and ready. To
prevent gorouter from sending any data while the check is performed, the TLS
handshake is delayed until the TCP connection could be established to the
application. If the connection cannot be established, no TLS handshake is
performed and the connection is closed. Because the `ClientHello` from gorouter
is still pending in the connection this results in a connection reset towards
gorouter. Together with the `httptrace` library in gorouter we can then see that
we never obtained a connection and can therefore safely retry any request.

The flow of a new connection that is established to a application looks like
this:

```mermaid
sequenceDiagram
    gorouter ->> harald: [TCP] SYN
    harald ->> gorouter: [TCP] SYN,ACK
    gorouter ->> harald: [TCP] ACK
    gorouter ->> harald: [TLS] Client Hello
    harald ->> application: [TCP] SYN
    application ->> harald: [TCP] SYN,ACK
    harald ->> application: [TCP] ACK
    harald ->> gorouter: [TLS] Server Hello
    Note over gorouter, application: Normal continuation of the connection
```

And in case the connection to the application fails:

```mermaid
sequenceDiagram
    gorouter ->> harald: [TCP] SYN
    harald ->> gorouter: [TCP] SYN,ACK
    gorouter ->> harald: [TCP] ACK
    gorouter ->> harald: [TLS] Client Hello
    harald ->> application: [TCP] SYN
    application ->> harald: [TCP] RST
    harald ->> gorouter: [TCP] RST
```

### Feature Comparison with enovy

This list is limited to the features of enovy we actually use:

| Feature                                                  |     envoy     |    harald     |
|----------------------------------------------------------|:-------------:|:-------------:|
| TLS termination                                          |       X       |       X       |
| Dynamic shutdown of listeners                            | X<sup>1</sup> |       X       |
| Multiple 1:1 mappings from listening to target addresses |       X       |       X       |
| Reject connections when target address is unavailable    |       X       | X<sup>2</sup> |

<sup>1</sup> replaces the certificates on the fly which causes the TLS handshake
to fail
<sup>2</sup> does not respond to the client hello and closes the
connection instead

Obviously envoy has far more features but since we only use a small subset and
have very specific needs it comes short of our requirements.
