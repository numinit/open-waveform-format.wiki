# MIME Type

`application/x-owf+binary`

# Rationale

The OWF binary format is designed to be smaller and less resource-intensive to parse than the JSON format. It is also extremely well-suited to pub-sub usecases where a client only cares about messages from a set of channels: the client can skip unpacking channels it doesn't need to worry about.

# Transport layer

Clients supporting this format can be created easily to send OWF data on raw TCP/UDP sockets. HTTP works as a transport layer as well, although some of the data included in HTTP headers is redundant with what the format specifies.

# Layout

```c
typedef struct owf_header {

} owf_header_t;
```