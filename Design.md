# Rusticata

## Motivation

Rusticata is a **proof of concept** of an implementation of safe parsers in
Suricata, and achieving good performance.

This implies using a high-level, fast language. One main objective is to isolate
the sensible actions (like parsing) while the low-level ones remain in C.

An additional motivation is to write parsers that can focus only on the parsing,
and does not have to take care of the networking code, the signatures engine,
nor of the support functions like sending alerts.

Important note: there is no intention of rewriting Suricata in Rust! The goal is to demonstrate
feasibility, and have only a few targeted components written in Rust.

## Language choice

Several languages were studied, and the chosen language is Rust. The main
advantages are:

- memory-safe (required for safety): no allocation, guarded access to buffers, etc.
- strongly typed
- thread-safe
- no garbage collector, variables lifetimes are known during the compilation. A garbage collector can kill performances when it starts collecting memory, and makes multi-threading difficult (some solutions exist, but not in common languages).
- ABI-efficient: no conversion needed to call functions or exchange data between C and Rust
- efficient: ability to manipulate data in zero-copy mode
- good community, documentation, and many libraries: essential to drive developers

## Overview

The code is split in 3 parts:
 
1. the C code, part of Suricata (as a fake app-layer)
2. the Rusticata library
3. the parsers

Note: a Rust project is called a crate (similar to a library).

### Design choices

These choices are the key points that were considered during the implementation:

- Separation of memory: the C part manages its memory, Rust manages its memory,
  and no allocation done on a side is freed on the other.
- Signatures engine: the engine is part of Suricata, there is no intention of
  duplicating its work or behavior, it is used as usual.
- Parsers registration: while it could be possible to send packets to Rust and
  let it do the dispatch, it is not a good thing because it would re-create a
  dispatch logic, and have different parts of code doing the same thing. The
  parsers are registers as any other parsers in the C code.

### The parsers

Parsers only do the parsing of the data, so they take a buffer (slice) as input,
and return a structure describing the parsed data.

They are not compiled one by one, they are part of the [Rusticata](https://github.com/rusticata/rusticata) crate (see [next section](#the-rusticata-library)).

Writing a parser can be difficult, and if not properly written, maintenance is
hard and code is error-prone. For these reasons, using a parser generator was
decided (even if not mandatory).

The parser generator is [nom](https://github.com/Geal/nom). Nom allows to describe the content, and it generates the matching parser during the build.

For ex, instead of reading bytes directly and interpreting them like (pseudo-code):

```rust
b1 = read_next_byte(&i);
type = b1 as u;
b2 = read_next_byte(&i);
b3 = read_next_byte(&i);
length = b2 >> 8 + b3; // big-endian
```

The generator allows to describe the layout of data, and not mix the code
reading data and the code creating the structure (pseudo-code):

```rust
parse_record(&i) {
  type:   be_u8,
  length: be_u16,
```

A very simple parser using Nom is the [NTP
parser](https://github.com/rusticata/ntp-parser/blob/master/src/ntp.rs). The
unit tests at the end of this file shows how to use the parser.

The parsers are completely independent from Rusticata: they can be used in other
Rust projects as well.

Note that using a parser generator is not mandatory in Rusticata. Parsing functions can be written directly.

### The Rusticata library

The Rust crate has several objectives:

- provide an interface (Trait) for parsers. All parsers must implement the
  [RParser Trait](https://github.com/rusticata/rusticata/blob/master/src/rparser.rs)
- provide an abstraction on support functions (logging)
- manage all the Rust parsers
- expose the C functions for Suricata

During the build, the Rust compiler creates a shared library containing all the
Rust code (including the parsers). This shared library is linked to Suricata at
build time (Suricata [`configure.ac`](https://github.com/rusticata/suricata/blob/rust/configure.ac#L1872-L1895) is modified).

Creating one library per parser is possible (using a link crate for each
RParser), it was not done because it adds lots of libraries and was not required
initially.

Creating a static library is possible, even if it adds some complexity in the
`configure.ac` script to link to the Rust runtime correctly.

### Suricata Rust app-layer

A [fake app-layer](https://github.com/rusticata/suricata/blob/rust/src/app-layer-rust.c) was implemented to act as a proxy for Rust functions.

The [real rust functions](https://github.com/rusticata/suricata/blob/rust/src/app-layer-rust.h#L47-L65) are defined as `extern "C"` and called as usual from C.

The Rust parser context is stored in the [`RustState` C object](https://github.com/rusticata/suricata/blob/rust/src/app-layer-rust.h#L98-L115) as an opaque
pointer.

After calling the parse function, the return value is checked. This value is
used as a bit field: the lowest 8 bits are used to store the status, some higher
bits are used to indicate that parser events are available.

Rule keywords are implemented in the [`detect-rust.c`](https://github.com/rusticata/suricata/blob/rust/src/detect-rust.c) file. They are used almost
as usual, except some `#ifdef` directives must be added to ensure the code will
link correctly if the rust parser is disabled.

### App-layer and multiple parsers registration

One important point is the fact that the Rust code could contain multiple parsers (for ex, NTP and
TLS). There are different choices for the registration:

- register only one app-layer listening to multiple ports, send data to Rust which does the
  dispatch. This solution was not chosen because it means re-creating dispatch code in Rust which
  duplicates Suricata's work.
- register one app-layer per Rust parser: not possible at the moment in Suricata, but only because
  of a few details (like static function to get the parser name). This seems a good solution, but
  was not implemented yet (not a priority to show the proof-of-concept).

### Logging functions

During the initialization of the Rusticata library, the Suricata logging function is passed to Rust
using a configuration structure. Rust registers it, and wraps all of its logging functions to use
it.

This means that all Rust code uses natively the Suricata logging framework, with adequate log
levels.

Note that Rust sends already formatted, and null-terminated strings to the C logging function.

## Full example: the TLS parser

The TLS parser is based on the following RFCs:

- [RFC 2246](https://tools.ietf.org/html/rfc2246): The TLS Protocol Version 1.0
- [RFC 4346](https://tools.ietf.org/html/rfc4346): The Transport Layer Security (TLS) Protocol Version 1.1
- [RFC 4366](https://tools.ietf.org/html/rfc4366): Transport Layer Security (TLS) Extensions
- [RFC 4492](https://tools.ietf.org/html/rfc4492): Elliptic Curve Cryptography (ECC) Cipher Suites for Transport Layer Security (TLS)
- [RFC 4507](https://tools.ietf.org/html/rfc4507): Transport Layer Security (TLS) Session
  Resumption without Server-Side State
- [RFC 5077](https://tools.ietf.org/html/rfc5077): Transport Layer Security (TLS) Session
  Resumption without Server-Side State
- [RFC 5246](https://tools.ietf.org/html/rfc5246): The Transport Layer Security (TLS) Protocol Version 1.2
- [RFC 5430](https://tools.ietf.org/html/rfc5430): Suite B Profile for Transport Layer Security (TLS)
- [RFC 5746](https://tools.ietf.org/html/rfc5746): Transport Layer Security (TLS) Renegotiation Indication Extension
- [RFC 6066](https://tools.ietf.org/html/rfc6066): Transport Layer Security (TLS) Extensions: Extension Definitions
- [RFC 6520](https://tools.ietf.org/html/rfc6520): Transport Layer Security (TLS) and
  Datagram Transport Layer Security (DTLS) Heartbeat Extension
- [RFC 6961](https://tools.ietf.org/html/rfc6961): The Transport Layer Security (TLS)
  Multiple Certificate Status Request Extension
- [RFC 6962](https://tools.ietf.org/html/rfc6962): Certificate Transparency
- [RFC 7027](https://tools.ietf.org/html/rfc7027): Elliptic Curve Cryptography (ECC) Brainpool Curves
  for Transport Layer Security (TLS)
- [RFC 7301](https://tools.ietf.org/html/rfc7301): Transport Layer Security (TLS)
  Application-Layer Protocol Negotiation Extension
- [RFC 7366](https://tools.ietf.org/html/rfc7366): Encrypt-then-MAC for Transport Layer Security (TLS) and
  Datagram Transport Layer Security (DTLS)
- [RFC 7627](https://tools.ietf.org/html/rfc7627): Transport Layer Security (TLS) Session Hash and
  Extended Master Secret Extension
- [RFC 7685](https://tools.ietf.org/html/rfc7685): A Transport Layer Security (TLS) ClientHello Padding Extension
- [RFC 7919](https://tools.ietf.org/html/rfc7919): Negotiated Finite Field Diffie-Hellman Ephemeral Parameters
  for Transport Layer Security (TLS)
- [draft-agl-tls-nextprotoneg-03](https://tools.ietf.org/html/draft-agl-tls-nextprotoneg-03): Transport Layer Security (TLS) Next Protocol Negotiation Extension

They are not all implemented or fully supported.

### Example of C to Rust code path: probing function

In its standard behavior, Suricata calls a probe function on packets to detect the application layer protocol.

The probing function [RustProbingParser](https://github.com/rusticata/suricata/blob/rust/src/app-layer-rust.c#L209) calls the Rust function [r_probe_tls](https://github.com/rusticata/rusticata/blob/master/src/tls.rs#L243).
This function is implemented by a macro, which wraps the C arguments, builds a slice from the `const char *`, and calls [`TlsParser::probe`](https://github.com/rusticata/rusticata/blob/master/src/tls.rs#L220-L229).

Note that wrapping `const char *` is cheap, because building a slice does not copy any data. The [lifetime](#lifetime) of the slice is linked to the one of the `const char *`, so it cannot be used when the function returns (or, a copy has to be made, but only if the Rust code wants to keep data for later use).

The probe function is a match on two bytes, which is very easily written in rust:

```rust
match (i[0],i[1],i[2]) {
    (0x14...0x17,0x03,0...3) => true,
    _ => false,
}
```

Match is true if first byte is between `0x14` and `0x17` and second is `0x03` and third is between `0` and `3`.

### Parsing of packets

The C parser is defined in [app-layer-rust.c](https://github.com/rusticata/suricata/blob/rust/src/app-layer-rust.c).

The parsing function path is similar, except a Rust state has to be allocated. This is done in
[RustStateAlloc](https://github.com/rusticata/suricata/blob/rust/src/app-layer-rust.c#L110-L120) by calling `r_tls_state_new`, which is a macro wrapping arguments and calling [TlsParserState::new](https://github.com/rusticata/rusticata/blob/master/src/tls.rs#L46-L57). This Rust object is returned as a opaque pointer to the C code.

When parsing packets, Suricata calls [RustParseToServer](https://github.com/rusticata/suricata/blob/rust/src/app-layer-rust.c#L224), which calls `r_tls_parse`. Arguments are wrapped and passed to [`TlsParser::parse`](https://github.com/rusticata/rusticata/blob/master/src/tls.rs#L231), which does the dissection work.

### TLS parser

### State Machine

Since the parsing of the packets was working quite fast, an implementation of the TLS state machine was added.
The TLS state machine is pretty complex: there are different paths (if the server provided a certificate, if
the client asked to resume a session, etc.). For most transitions, the message type is enough to determine the next
transition, but for some the content of the packet has to be inspected.

Rust makes it pretty easy: for each transition, the old state and the parsed message is provided to the
[`tls_state_transition`](https://github.com/rusticata/tls-parser/blob/master/src/tls_states.rs#L77)
function, which returns the new state using a match.

The implementation is done in the file
[tls_state_machine.rs](https://github.com/rusticata/tls-parser/blob/master/src/tls_states.rs).

### Fragmentation

There are multiple ways to fragments data in TLS, and they are very often found during connections,
especially for the certificate messages. There are multiple cases:

- a single TLS record split across multiple TCP chunks
- multiple TLS records split across multiple TCP chunks


But, on top of that, TLS defines application-level fragmentation for TLS records, which means we
have new sub-cases:

- multiple TLS messages contained in a single TLS record
- a single TLS message split across multiple TCP records
- multiple TLS messages split across multiple TCP records

Note that TLS also defines a per-layer defragmentation buffer (one for handshake, one for
application data, etc).

A bad handling of all these cases would mean lots of reallocations or copies of data, and lots of
unsafe pointer arithmetic. The objective here is to stay zero-copy when possible, and handle other
cases in a safe mode.
This is exactly where a good memory-managed language shines!

In this implementation, the parser tries to parse first a record. If not complete, if adds (copies)
data in a buffer and waits for the next packet. If complete, then data are parsed (zero-copy).

When the record size is checked, the next step is to do the same for messages: the parser tries to
read messages. If a messages is read, data are consumed. When an incomplete message is encountered,
its content (and not all the buffer containing previous record) is copied.

Safeguards have been added to check buffer size (TLS defines that a record cannot exceed 2^16 bytes,
and a message 2^24 bytes).

The total defragmentation code is around 10 lines, is memory-safe, and handles all the previous
cases in zero-copy when possible (i.e no defragmentation required).

Code is in function
[`TlsParser::parse_record_level`](https://github.com/rusticata/rusticata/blob/master/src/tls.rs#L145-L150).

### Detection keywords

The detection is, at the moment, the less advanced part of this proof of concept.

There are two types of detection implemented:

- regular detection rules, using keywords
- parser events

Keyword detection is implemented in
[detect-rust.c](https://github.com/rusticata/suricata/blob/rust/src/detect-rust.c). It is very
similar to classical keyword detection in Suricata: rules are registered and match as usual, and
only when keyword data are requested, a get call to the rust code is issued (with the rust state as
arguments) and returns data.

This is very simple, by choice: this allows to keep all the detection code and logic inside
Suricata, without duplicating code in Rust.

Important note: the keyword names (`rust.xxx.yyy`) and syntax are only examples. The names will probably change.

For ex:
```
alert rust any any -> any any (msg:"Rust TLS Ciphers test match"; rust.tls.cipher:TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256; sid:123456; rev:1;)
alert rust any any -> any any (msg:"Rust TLS weak DH parameters"; rust.tls.kx_min_dh_bits:1024; sid:123457; rev:1;)
alert rust any any -> any any (msg:"Rust TLS weak ECDH parameters"; rust.tls.kx_min_ecdh_bits:200; sid:123458; rev:1;)

alert rust any any -> any any (msg:"Rust TLS anonymous Diffie-Hellman negotiation"; rust.tls.cipher.kx:adh; sid:123459; rev:1;)
```

Parser events are a bit different: when an anomaly is detected during the parsing, it is notified
using the return value of the Rust code to the Suricata app-layer. The layer asks for the event
definition and calls the C functions to notify the event.

Note that events definition cause some code duplication (the enum of possible values, for ex.)
between Rust and C. This could be solved by extraction a header file from the Rust code.

For ex:
```
alert rust any any -> any any (msg:"Rust TLS heartbeat overflow attempt"; flow:established; app-layer-event:rust.overflow_heartbeat_message; flowint:rust.anomaly.count,+,1; classtype:protocol-command-decode; sid:123707; rev:1;)
alert rust any any -> any any (msg:"Rust TLS invalid state"; flow:established; app-layer-event:rust.invalid_state; flowint:rust.anomaly.count,+,1; classtype:protocol-command-decode; sid:123708; rev:1;)
alert rust any any -> any any (msg:"Rust TLS record incomplete"; flow:established; app-layer-event:rust.record_incomplete; flowint:rust.anomaly.count,+,1; classtype:protocol-command-decode; sid:123709; rev:1;)
alert rust any any -> any any (msg:"Rust TLS record with extra bytes"; flow:established; app-layer-event:rust.record_with_extra_bytes; flowint:rust.anomaly.count,+,1; classtype:protocol-command-decode; sid:123710; rev:1;)
alert rust any any -> any any (msg:"Rust TLS record overflow"; flow:established; app-layer-event:rust.record_overflow; flowint:rust.anomaly.count,+,1; classtype:protocol-command-decode; sid:123711; rev:1;)
```

## State of the project

Parsers:

- [TLS](https://github.com/rusticata/tls-parser): done
- [DER](https://github.com/rusticata/der-parser): working for a subset of DER/BER, no support of ASN.1 description
- [X509](https://github.com/rusticata/x509-parser): not implemented
- [SNMP](https://github.com/rusticata/snmp-parser): basic functions working, based on the DER parser. No full support
- [NTP](https://github.com/rusticata/ntp-parser): working

## Notes on Rust

### Rust usage tips/remarks

Maybe the most important keyword is `match`. It allows matching types, values, use values/patterns/wildcards, and more importantly checks that patterns are exhaustive, and that all branches of a match returns the same type.
```rust
match msg {
  TlsMessage::Handshake(ref r) => {
    // executed if message type is TlsMessage::Handshake
    // A reference r allows to access the content of the handshake message
  },
  TlsMessage::Alert(_) => { /* check for type Alert, with any content */ },
  _ => { /* default pattern */ },
}
```
See the [Rust documentation on match](https://doc.rust-lang.org/beta/book/match.html).

The `return` keyword is often omitted:
```rust
pub fn foo() -> u32 {
  return 0;
}
```
is the same as
```rust
pub fn foo() -> u32 {
  0
}
```
Note the absence of semicolon.

This can also be used inside any instruction:
```rust
let x = if condition { 0 }  else { 1 };
```

### Const variables, types

Rust is strongly typed, so operations *must* be using the expected types, and conversions must be explicit if required.
```rust
let a : u32 = 2;
let b : u16 = 3;
let c = a + b; // fails: expected u32, found u16
let c = a + (b as u32); // ok
```

Variables are **always** constant by default, unless they are explicitly declared mutable using the `mut` keyword.

### Slices

A slice is a view on a memory contiguous region. It can be seen as a pointer to a buffer, but it also knows the size of the buffer (every access is checked).
For example, the equivalent of a `const char *` in C would be `&[u8]` (address of a slice containing unsigned characters).

Note that a slice cannot grow (a slice is a view, there would be no guaranty that the extension is still valid). Shrinking a slice is simply creating a new one (shorter) from the existing.

A very important property of slices is that they are **zero-copy**: if an object is created containing a slice, then nothing is copied. This concept is heavily used in rusticata to create zero-copy parsers.

The following example shows that concept:
```rust
struct Object {
  data: &[u8],
}

pub fn my_function(i: &[u8]) -> Object {
  return Object { data: i };
}
```
In this example, a new `Object` is creates from the buffer. Nothing is copied.
Note that this code is invalid (see next section, lifetimes)

### Lifetimes

The previous example is problematic: if the input buffer `i` is freed, then the object would have a pointer to a freed buffer `data`. For that reason, the Rust compiler refuses to compile this example.
One solution is to tell Rust that the _lifetime_ of `Object` cannot be greater than the lifetime of `data`.

A lifetime is a way to manage the scope of a variable, and tell Rust when it is valid, or when it can be freed. This is a key concept of Rust.

We modify the previous function:
```rust
pub fn my_function<'a>(i: &'a[u8]) -> Object<'a> {
  return Object { data: i };
}
```
We declare an explicit lifetime `'a`, and say: the function will return an object `Object` whose lifetime is the same as the lifetime of the input slice `i`.
Now, if the compiler detects that an `Object` is created and would outlive the `data` slice, it will fail to build and tell the user to fix the lifetime.

In particular, this means that the following:
```rust
{
  let i = get_input_buffer();
  let obj = my_function(i);
  return obj;
}
```
is invalid, because `obj` would survive while `i` will be destroyed at the end of the function (a variable is usually destroyed at the end of its definition block).
If `i` is not destroyed, it is possible to return `obj`. That will 'transfer' the ownership of the variable to the next variable.

See [Rust documentation on lifetimes](https://doc.rust-lang.org/beta/book/lifetimes.html) for details.

## Lessons learnt

- Rust is not so easy
- You cannot learn Rust without learning lifetimes
- Strong typing is great
- Parser development time is really shortened
