# Writing new parsers

Requirements:

 * the Rust toolchain
 * internet access (cargo will fetch dependencies)

In this tutorial, we'll briefly cover how to create a new parser. We'll use a simple protocol as an example, the RADIUS
 protocol.

* [RFC 2865](https://tools.ietf.org/html/rfc2865): Remote Authentication Dial In User Service (RADIUS)

## Architecture

Split parsers (which read the data and fill structures) from interpretation. It's very important, for several reasons:
 - it makes reusing your parsers in other projects very hard
 - it makes debugging harder: if your parser returns an error when reading an object, then you cannot print the object.
   Instead, build the object with the invalid value, and check it in the analysis code.

In this tutorial, we'll only create the parser.

Create the initial cargo crate:

```
$ cargo new --lib radius-parser
     Created library `radius-parser` project
$ cd radius-parser
$ cargo build
   Compiling radius-parser v0.1.0 (file:///home/pollux/CODE/RUST/radius-parser)
    Finished dev [unoptimized + debuginfo] target(s) in 0.11 secs
```

Add the required dependencies to your `Cargo.toml` file:
```
[dependencies]
nom = {version = "^2.0", features = ["verbose-errors"]}
```

Create an empty file `src/radius.rs` that will contain the parser.

Import `nom` in your `src/lib.rs` file:
```
#[macro_use]
extern crate nom;

mod radius;
pub use radius::*;
```

## Define the structures

In [RFC 2865](https://tools.ietf.org/html/rfc2865), we see that Radius packets are defined as:
```
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |     Code      |  Identifier   |            Length             |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                                                               |
   |                         Authenticator                         |
   |                                                               |
   |                                                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |  Attributes ...
   +-+-+-+-+-+-+-+-+-+-+-+-+-

   Code

      The Code field is one octet, and identifies the type of RADIUS
      packet.  When a packet is received with an invalid Code field, it
      is silently discarded.

      RADIUS Codes (decimal) are assigned as follows:

        1       Access-Request
        2       Access-Accept
        3       Access-Reject
        4       Accounting-Request
        5       Accounting-Response
       11       Access-Challenge
       12       Status-Server (experimental)
       13       Status-Client (experimental)
      255       Reserved
```

We'll start by defining the `enum` for RADIUS codes:
```rust
#[derive(Debug,PartialEq)]
#[repr(u8)]
pub enum RadiusCode {
    AccessRequest = 1,
    AccessAccept = 2,
    AccessReject = 3,
    AccountingRequest = 4,
    AccountingResponse = 5,
    AccessChallenge = 11,
    StatusServer = 12,
    StatusClient = 13,
    Reserved = 255,
}
```

Then, we define the structure to hold RADIUS data:
```rust
#[derive(Debug,PartialEq)]
pub struct RadiusData<'a> {
    pub code: u8,
    pub identifier: u8,
    pub length: u16,
    pub authenticator: &'a [u8], // 16 bytes
    pub attributes: Option<&'a[u8]>,
}
```

Note the following points:

 * The `<'a>` notation is the declaration of a lifetime. It is used by Rust to ensure that
   pointers on data (`authenticator` and `attributes`) will never be freed before a `RadiusData` object containing them.
   This is the Rust way of safely managing memory without a garbage collector.

## Write the parser

```rust
pub fn parse_radius_data(i:&[u8]) -> IResult<&[u8],RadiusData> {
    do_parse!(i,
        c:    be_u8 >>
        id:   be_u8 >>
        len:  be_u16 >>
        auth: take!(16) >>
        attr: cond!(len > 20, take!(len - 20)) >>
        (
            RadiusData {
                code: c,
                identifier: id,
                length: len,
                authenticator: auth,
                attributes: attr,
            }
        )
    )
}
```

## Use unit tests

`cargo test` is your friend!

Write as many unit tests as possibles, covering different parts of your parser.

Test often

We add two directories to our crate: `assets`, to store raw data, and `tests`, to store the unit tests.

We add a file `tests/access_request.rs`:
```rust
extern crate radius_parser;
use radius_parser::*;

static RADIUS_ACCESS_REQ: &'static [u8] = include_bytes!("../assets/radius_access-request.bin");

#[test]
fn test_access_request() {
    let res = parse_radius_data(RADIUS_ACCESS_REQ);

    println!("{:?}", res);
}
```

To run the tests, use `cargo test`.

Note that, by default, tests output is not displayed. Test output can be recovered (e.g. for debugging) 
by passing `--nocapture` to the test binaries:
```
cargo test -- --nocapture
```

## Publish your code

## Tips

* *Don't use unsafe code*: a parser should not require unsafe code
* *Compile frequently*: it's easier to debug a build error when you know precisely what code caused it, rather than
  writing thousands of lines before compiling. This is especially true for Rust macros, which can be difficult to debug.
* *Be very careful with `panic!` or `unwrap()`*: these expressions will cause the termination of the application, avoid
  them, or be sure that unwrapping a value will never fail
* *Don't mix parsing and interpreting/analyzing*: it is tempting to mix both, but it makes using parsers in different
  applications very hard. It also makes the parsing step difficult to follow when it fails.
* *Use the Rust playground*: if asking for help, you can use the Rust playground to share code, in an interface allowing
  to build it, run it etc. [This Rust playground](http://play.integer32.com/) even has support for nom.

## Useful links

* [Nom's documentation](http://rust.unhandledexpression.com/nom/index.html)
* [Making a new parser from scratch](https://github.com/Geal/nom/blob/master/doc/making_a_new_parser_from_scratch.md)

* [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures): lots of PCAP files containing captures
  of many different network protocols
