# Writing new parsers

Requirements:

 * the Rust toolchain
 * internet access (cargo will fetch dependencies)

In this tutorial, we'll briefly cover how to create a new parser. We'll use a simple protocol as an
example, the RADIUS protocol.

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

## Write a simple parser

We use `nom` to describe how to read each field. Since the definition of radius data is very simple, we'll only have to
use basic functions to read the fields as big-endian integers, and take a number of bytes for the other fields.

The parser will then build and return a structure `RadiusData`.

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

Notes:

 * No allocation is required: the `RadiusData` structure is allocated on the stack, and ownership
   will be transferred to the caller function. Rust takes care of the memory.
 * Parser is zero-copy: when taking data (for ex. in `auth: take!(16)`, nothing is allocated or
   copied: only a sub-slice is created (represented in memory as a pointer + length).

## Improve it

Our parser only reads the very basic fields of RADIUS data, it does not support reading attributes
for now.

The specifications define the attributes as following:
```
   A summary of the Attribute format is shown below.  The fields are
   transmitted from left to right.

    0                   1                   2
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
   |     Type      |    Length     |  Value ...
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
```

Attributes are simple TLVs, and a list of known types is also defined in the specifications.

There are two different strategies here: we could only read the TLV structures and store them as
opaque values, or we can parse them in depth. For this tutorial, we'll do implement both solutions,
to improve our parser incrementally.

Define the structure:
```rust
#[derive(Debug,PartialEq)]
pub struct RadiusAttribute<'a> {
    pub typ: u8,
    pub len: u8,
    pub val: &'a [u8],
}
```

Write the parser for an attribute:
```rust
pub fn parse_radius_attribute(i:&[u8]) -> IResult<&[u8],RadiusAttribute> {
    do_parse!(i,
        t: be_u8 >>
        l: be_u8 >>
        v: take!(l-2) >>
        (
            RadiusAttribute {
                typ: t,
                len: l,
                val: v,
            }
        )
    )
}
```

We now need to call our parser for attributes from the `RadiusData` parser. This is where `nom` is
great: it allows to *combine* parsers very easily.
We have a parser for *one* attribute. To read many attributes at once (reapplying the parser), we
can use:
```rust
many1(i, parse_radius_attribute)
```

What we need here is a bit more complicated: we want to take some bytes and apply the parser only to
these bytes. In the `parse_radius_data` function, the parsing of attributes becomes:
```rust
        attr: cond!(len > 20,
                    flat_map!(take!(len - 20),complete!(many1!(parse_radius_attribute)))
        ) >>
```

Then, the structure must be adapted, since instead of a slice, we now need to store a vector of
`RadiusAttribute`:
```rust
pub struct RadiusData<'a> {
    // [fields omitted]
    pub attributes: Option<Vec<RadiusAttribute<'a>>>,
}
```

Note: The expression `take!(l-2)` is dangerous, since if `l` is 0 or 1, this would result in a
attempt to read a negative length. In debug mode, this attempt will be detected (and code will
panic), but not in release mode. To prevent that, `l` must be tested.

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
## Strict parsers vs laxist mode

In the above parser, the `RadiusData` structure has a `code` field, which should be a `RadiusCode`.
It is possible to read the code and return the enum value directly, changing `parse_radius_data`:
```rust
            RadiusData {
                code: RadiusCode::from_u8(c),
                // [fields omitted]
            }
```

While this seems a good idea, it will create some problems in some cases: if the code doesn't match
a known value, it cannot be casted as a `RadiusCode`. If the parser fails when encountering invalid
values, that also means that it won't be able to return a `RadiusData` struct.

There are many solution, my advice here is to read the value (and store it) as an integer, and add a
function to get a `RadiusCode`. This allows using the parser in situations where invalid values must
be detected and analyzed, for example in software like Suricata.

In our example, we add a function returning a `Option<RadiusCode>`. If the cast fails, it will
return None. The function should be a simple pattern matching of all possible values, but instead of
writing it, we can use a crate to auto-generate the code. This adds a dependency on the
`enum_primitive` crate.
```rust
impl<'a> RadiusData<'a> {
    pub fn get_code(&self) -> Option<RadiusCode> {
        RadiusCode::from_u8(self.code)
    }
}
```

## Publish your code

## Tips

* *Don't use unsafe code*: a parser should not require unsafe code
* *Write incrementally and compile frequently*: it's easier to debug a build error when you know precisely what code caused it, rather than
  writing thousands of lines before compiling. This is especially true for Rust macros, which can be difficult to debug.
* *Be very careful with `panic!` or `unwrap()`*: these expressions will cause the termination of the application, avoid
  them, or be sure that unwrapping a value will never fail
* *Don't mix parsing and interpreting/analyzing*: it is tempting to mix both, but it makes using parsers in different
  applications very hard. It also makes the parsing step difficult to follow when it fails.
* *Use the Rust playground*: if asking for help, you can use the Rust playground to share code, in an interface allowing
  to build it, run it etc. [This Rust playground](http://play.integer32.com/) even has support for nom.
* *Expect invalid values*: do not write a parser working only for valid data, but check for all
  possible errors, trying to be exhaustive.

## Useful links

* [Nom's documentation](http://rust.unhandledexpression.com/nom/index.html)
* [Making a new parser from scratch](https://github.com/Geal/nom/blob/master/doc/making_a_new_parser_from_scratch.md)

* [Wireshark sample captures](https://wiki.wireshark.org/SampleCaptures): lots of PCAP files containing captures
  of many different network protocols
