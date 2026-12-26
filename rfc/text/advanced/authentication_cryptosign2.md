## Cryptosign2-based Authentication {#cryptosign2auth}

*WAMP-Cryptosign2* is a WAMP authentication method based on public-private key cryptography, using [Ed25519](https://ed25519.cr.yp.to/) digital signatures as described in [@!RFC8032]. *Client* and *Router* authenticate each other: both prove that they hold the private key which belongs to their public key.

WAMP-Cryptosign2 is the successor of [WAMP-Cryptosign](#cryptosignauth), and SHOULD be used instead of it. It is a separate authentication method with its own name, `"cryptosign2"`, and the two methods do not interoperate.

### Motivation {#cryptosign2-motivation}

*This section is non-normative.*

In WAMP-Cryptosign, each side signs 32 bytes which were chosen by the other side, optionally combined with the TLS channel ID using XOR. This has three weaknesses:

1. **No domain separation**: a signature does not tell whether it was made by a client or by a router, or for which purpose. A signature made in one role can be presented in the other one.
2. **Signing oracle**: with [Router Authentication](#routerauth), a router signs a value chosen by a client which is not authenticated yet. If the router uses the same key to authenticate to another router, an attacker can have it sign the challenge of the other router, and join there under the identity of the first one.
3. **Malleable channel binding**: XOR can be reversed. Whoever chooses the challenge can also choose it so that the channel ID cancels out, and the signature is then valid for a different TLS connection.

In WAMP-Cryptosign2, both sides instead sign the hash of a *transcript* of the handshake. The transcript starts with a label for the role of the signer, and contains the public keys and fresh random values of both sides, as well as the TLS channel binding. This is the approach also taken by the `CertificateVerify` message of TLS 1.3 [@?RFC8446].

### Overview {#cryptosign2-overview}

The handshake uses the regular messages of [WAMP-level authentication](#auth-methods), with one roundtrip more than an unauthenticated session:

{align="left"}
        ,------.                               ,------.
        |Client|                               |Router|
        `--+---'                               `--+---'
           |                HELLO                 |
           |  client key, client nonce            |
           | ------------------------------------->
           |                                      |
           |              CHALLENGE               |
           |  router key, router nonce,           |
           |  router signature                    |
           | <-------------------------------------
           |                                      |
           |  verify the router signature         |
           |                                      |
           |             AUTHENTICATE             |
           |  client signature                    |
           | ------------------------------------->
           |                                      |
           |        verify the client signature   |
           |                                      |
           |           WELCOME or ABORT           |
           | <-------------------------------------
        ,--+---.                               ,--+---.
        |Client|                               |Router|
        `------'                               `------'

Client and router each have a long-term Ed25519 key pair. How the public keys are distributed and configured is outside the scope of this method.

### Encoding of Values {#cryptosign2-encoding}

In WAMP messages, all public keys, nonces and signatures are strings with the hexadecimal encoding of the raw bytes, without a prefix such as `0x`. A sender MUST use lowercase digits. A receiver MUST reject values which are not valid, or which do not have the length specified here.

In the [transcript](#cryptosign2-transcript), the raw bytes are used, not their hexadecimal encoding.

### HELLO {#cryptosign2-hello}

The client starts the authentication with a `HELLO` message, which includes `"cryptosign2"` in `HELLO.Details.authmethods|list`:

{align="left"}
```json
[1, "realm1", {
    "roles": {"caller": {}, "subscriber": {}},
    "authmethods": ["cryptosign2"],
    "authid": "client01@example.com",
    "authextra": {
        "pubkey": "1adfc8bfe1d35616e64dffbd900096f23b066f914c8c2ffbb66f6075b96e116d",
        "nonce": "b26c1f87c13fc1da14997f1b5a71995dff8fbe0a62fae8473c7bdbd05bfb607d",
        "channel_binding": "tls-exporter"
    }
}]
```

`HELLO.Details.authextra|dict` contains:

| Field             | Type           | Required | Description |
|-------------------|----------------|----------|-------------|
| `pubkey`          | string         | yes      | The Ed25519 public key of the client (32 bytes). |
| `nonce`           | string         | yes      | The client nonce (32 bytes). |
| `channel_binding` | string or null | no       | The type of [TLS channel binding](#cryptosign2-channelbinding) requested by the client: `"tls-exporter"` or `"tls-unique"`. If missing or `null`, no channel binding is requested. |

The client nonce MUST be generated with a cryptographically secure random number generator, and MUST be fresh for each `HELLO` message. A client MUST NOT use a nonce again: the nonce is what assures the client that the signature of the router was made for this handshake, and not recorded in an earlier one.

`HELLO.Details.authid|string` MAY be provided. If it is missing, the router MAY determine the `authid` from the public key.

### CHALLENGE {#cryptosign2-challenge}

When a router receives a `HELLO` message and chooses to authenticate the client with WAMP-Cryptosign2, it MUST:

1. check that `pubkey` and `nonce` are present and valid,
2. check that a client with this public key may join, and under which realm, `authid` and `authrole`,
3. if channel binding was requested, check that it supports the requested type, and get the channel ID of the TLS connection over which it received the `HELLO` message,
4. generate the router nonce, using a cryptographically secure random number generator. It MUST be fresh for each `CHALLENGE` message, and MUST NOT be used again.
5. compute the [router signature](#cryptosign2-signatures).

If one of the checks fails, the router MUST NOT continue with WAMP-Cryptosign2. In particular, it MUST NOT continue without the channel binding that the client requested. It sends an `ABORT` message, or continues with another authentication method the client announced and the router allows (but see [Downgrade](#cryptosign2-downgrade)).

The router then sends:

{align="left"}
```json
[4, "cryptosign2", {
    "pubkey": "6ed32739ff04a6074044ff0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8b0",
    "nonce": "b05e6b8ad4d69abf74aa3be3c0ee40ae07d66e1895b9ab09285a2f1192d562d2",
    "signature": "25967579d7ed1e1b91602bf4f41576bbd7cfb0df880a85458ea3680e23afddfe4fccf2e2a95fcb202c6d6677e27999effaf17569c731af2e216e13f886f1790a",
    "channel_binding": "tls-exporter"
}]
```

`CHALLENGE.Extra|dict` contains:

| Field             | Type           | Required | Description |
|-------------------|----------------|----------|-------------|
| `pubkey`          | string         | yes      | The Ed25519 public key of the router (32 bytes). |
| `nonce`           | string         | yes      | The router nonce (32 bytes). |
| `signature`       | string         | yes      | The router signature (64 bytes). |
| `channel_binding` | string or null | no       | The type of TLS channel binding in use. This MUST be the type the client requested. If none was requested, it MUST be missing or `null`. |

### AUTHENTICATE {#cryptosign2-authenticate}

When the client receives the `CHALLENGE` message, it MUST:

1. check that `CHALLENGE.AuthMethod` is `"cryptosign2"`, and that `pubkey`, `nonce` and `signature` are present and valid,
2. check that `channel_binding` is the same as it requested,
3. if it is configured with the public key of the router (see [Trust in the Router Key](#cryptosign2-routerkey)), check that `pubkey` is this key,
4. verify the router signature, using its own values for everything it knows itself: its public key, its nonce, and the type and ID of the channel binding,
5. only then compute the [client signature](#cryptosign2-signatures).

If one of these checks fails, the client MUST send an `ABORT` message, and MUST NOT send a signature.

Otherwise, the client sends its signature (64 bytes):

{align="left"}
```json
[5, "5d6a9b2d812c237abd5b8eb9a978da269bd7026ea2f88a6fe5158cd264811573f76ad80241d5e2116b12ef1abcec026ba7afcb12f3ac212a39cbd9d61df91b0e", {}]
```

Only the signature is sent. Unlike with WAMP-Cryptosign, the signed message is not appended, as the router can compute it.

### WELCOME {#cryptosign2-welcome}

The router MUST verify the client signature, using the public key and the nonce from the `HELLO` message, and its own values for everything else. If the signature is valid, the router sends a `WELCOME` message with `"cryptosign2"` as the `authmethod`. Otherwise, it MUST send an `ABORT` message.

A router MUST accept only one `AUTHENTICATE` message for each `CHALLENGE` message.

The reason in an `ABORT` message SHOULD be one of the URIs for authentication in [Advanced Profile URIs](#ap-uris), for example `wamp.error.authentication_denied` if a signature is not valid. Peers MUST NOT rely on a specific reason.

### Transcript {#cryptosign2-transcript}

The transcript is a sequence of bytes with these 11 fields, in this order:

| No. | Field             | Length  | Value |
|-----|-------------------|---------|-------|
| 0   | `label`           | 32      | The role of the signer, see below |
| 1   | `authmethod`      | 11      | `cryptosign2` |
| 2   | `channel_binding` | 0 to 12 | The type of the channel binding: `tls-exporter` or `tls-unique`, or empty |
| 3   | `channel_id`      | 32 or 0 | The channel ID, or empty |
| 4   | `pubkey_router`   | 32      | The public key of the router |
| 5   | `pubkey_client`   | 32      | The public key of the client |
| 6   | `nonce_router`    | 32      | The router nonce |
| 7   | `nonce_client`    | 32      | The client nonce |
| 8   | `realm`           | 0       | Reserved for the requested realm, MUST be empty |
| 9   | `authid`          | 0       | Reserved for the requested `authid`, MUST be empty |
| 10  | `authrole`        | 0       | Reserved for the requested `authrole`, MUST be empty |

The label is one of:

* `wamp.auth.cryptosign2.sig.router` for the router signature
* `wamp.auth.cryptosign2.sig.client` for the client signature

Each field is encoded as its length in bytes, as an unsigned 16-bit integer in network byte order (big-endian), followed by the value. Text is encoded in UTF-8, without any normalization, and the length is the number of bytes, not of characters. An empty field is encoded as a length of `0`, that is the two bytes `0x00 0x00`. Every field MUST be present, also if it is empty.

With channel binding, both `channel_binding` and `channel_id` MUST NOT be empty. Without channel binding, both MUST be empty. An implementation MUST NOT compute or verify a signature if only one of them is empty.

The length prefixes together with the fixed number and order of the fields make the encoding unambiguous: two different sets of values never have the same transcript.

The transcripts of client and router are the same, except for the label. Both sides know all values when they need them. The fields for `realm`, `authid` and `authrole` are reserved for a future extension, by which a client could bind the identity it requests. As long as they are empty, the signatures do not cover these values. An implementation SHOULD nevertheless support the encoding of these fields, for which there is a [test vector](#cryptosign2-testvectors).

Any other change to the transcript requires a new authentication method with a new name.

### Signatures {#cryptosign2-signatures}

The signatures are computed as follows, where `transcript(label)` is the transcript with the respective label:

{align="left"}
```
router signature = Ed25519-Sign(router private key,
                       SHA-256(transcript(router label)))

client signature = Ed25519-Sign(client private key,
                       SHA-256(transcript(client label)))
```

`Ed25519-Sign` is Ed25519 as defined in [@!RFC8032], section 5.1, with the 32 bytes of the SHA-256 hash [@!RFC6234] as the message. The variants Ed25519ph and Ed25519ctx MUST NOT be used.

The following Python code (non-normative) computes the message to be signed:

{align="left"}
```python
import hashlib
import struct

def cryptosign2_message(label, channel_binding, channel_id,
                        pubkey_router, pubkey_client,
                        nonce_router, nonce_client,
                        realm=b"", authid=b"", authrole=b""):
    # without channel binding, channel_binding and
    # channel_id are both b""
    assert bool(channel_binding) == bool(channel_id)
    fields = [label, b"cryptosign2",
              channel_binding, channel_id,
              pubkey_router, pubkey_client,
              nonce_router, nonce_client,
              realm, authid, authrole]
    transcript = b"".join(
        struct.pack("!H", len(field)) + field
        for field in fields)
    return hashlib.sha256(transcript).digest()
```

### TLS Channel Binding {#cryptosign2-channelbinding}

With channel binding, the signatures are only valid for the TLS connection over which the messages are exchanged. For the background, see [@?RFC5056].

Support for channel binding is OPTIONAL. A client which connects over TLS SHOULD request it if its TLS implementation can provide the channel ID. A router MAY be configured to require channel binding, and then MUST send an `ABORT` message to clients which do not request it. A client MUST NOT request channel binding on a transport without TLS.

The type of the channel binding depends on the version of TLS which was negotiated:

| TLS version | `channel_binding` | Channel ID (32 bytes) |
|-------------|-------------------|-----------------------|
| 1.3         | `tls-exporter`    | The exported keying material as defined in [@!RFC9266]: label `EXPORTER-Channel-Binding`, empty context, 32 bytes |
| 1.2         | `tls-unique`      | The SHA-256 hash of the first TLS Finished message of the most recent handshake, as defined in [@!RFC5929] |

Note that the channel ID for `tls-unique` is the hash of the value defined in [@!RFC5929], not the value itself. `tls-unique` MUST NOT be used with TLS 1.3, for which it is not defined. As `tls-unique` has known weaknesses if the TLS connection does not use the extended master secret [@?RFC7627], TLS 1.3 SHOULD be used.

The channel ID MUST be taken from the local TLS implementation. It is never sent in a WAMP message, and an implementation MUST NOT use a channel ID it received from its peer.

If TLS is terminated before the router, for example by a load balancer, the channel IDs of client and router differ, and authentication with channel binding fails. This is intended: without channel binding, such an intermediary can not be detected.

### Security Considerations {#cryptosign2-security}

#### Trust in the Router Key {#cryptosign2-routerkey}

The router signature proves that the router holds the private key for the public key in the `CHALLENGE` message. It does not prove that this is the *right* router. A client SHOULD therefore be configured with the public key of the router, and check it as described in [AUTHENTICATE](#cryptosign2-authenticate). A client without this configuration has to rely on TLS to authenticate the router. For [router-to-router links](#r2r-links), the connecting router SHOULD always be configured with the key of the other one.

#### Use of Keys {#cryptosign2-keys}

A key which is used with WAMP-Cryptosign2 MUST NOT be used with WAMP-Cryptosign at the same time, neither by a router nor by a client. WAMP-Cryptosign signs any 32 bytes sent by the peer, and the message signed in WAMP-Cryptosign2 is a hash of 32 bytes. An attacker can therefore compute this hash, and get a valid WAMP-Cryptosign2 signature for it using WAMP-Cryptosign. This applies wherever the key is used: a single endpoint with WAMP-Cryptosign is enough to lose the protection for all others which share the key.

For the same reason, the key MUST NOT be used with any other protocol, or offered through any interface, that signs data of this form chosen by others. An implementation SHOULD compute the transcript in the component that holds the private key, rather than have it sign arbitrary hashes.

A router can use the same key pair to authenticate itself to clients, and as a client of another router. The labels ensure that a signature made in one role is not valid in the other one.

#### Replay {#cryptosign2-replay}

Both nonces are part of both signatures. A signature is therefore only valid for the handshake it was made for, provided that the side which verifies it has used a fresh nonce.

A router sends its signature to clients which are not authenticated yet. This is not a signing oracle: the router only signs a transcript which it has computed itself, with its own label and nonce.

#### Relay {#cryptosign2-relay}

Without channel binding, an attacker who can intercept the connection between client and router, for example with a fraudulently issued TLS certificate, can forward all messages of the handshake without changing them, and then take over the session. The signatures do not prevent that. Channel binding does, as the attacker needs two separate TLS connections, which have different channel IDs.

#### Scope {#cryptosign2-scope}

WAMP-Cryptosign2 authenticates the peers, but does not protect the messages exchanged. In particular, the signatures do not cover the requested realm, `authid` and `authrole`, the list of authentication methods, or the content of the `WELCOME` message. The router can assign other values than the client requested, and a client that relies on them has to check the `WELCOME` message. Confidentiality and integrity, also after the handshake, have to be provided by the transport. WAMP-Cryptosign2 SHOULD only be used over TLS, or over a local transport such as a Unix domain socket.

#### Downgrade {#cryptosign2-downgrade}

As the list of authentication methods is not covered by the signatures, WAMP-Cryptosign2 can not protect a peer that also accepts a weaker method. A client SHOULD only announce the methods it is willing to rely on, and MUST send an `ABORT` message if it receives a `CHALLENGE` for a method it did not announce. A router SHOULD NOT offer WAMP-Cryptosign on an endpoint, except to migrate existing clients, and then with a different key.

### Test Vectors {#cryptosign2-testvectors}

With the following keys and nonces:

{align="left"}
```
client_private_key:
  4d57d97a68f555696620a6d849c0ce582568518d729eb753dc7c732de2804510
client_pubkey:
  1adfc8bfe1d35616e64dffbd900096f23b066f914c8c2ffbb66f6075b96e116d
client_nonce:
  b26c1f87c13fc1da14997f1b5a71995dff8fbe0a62fae8473c7bdbd05bfb607d
router_private_key:
  d511fe78e23934b3dadb52fcd022974b80bd92bccc7c5cf404e46cc0a8a2f5cd
router_pubkey:
  6ed32739ff04a6074044ff0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8b0
router_nonce:
  b05e6b8ad4d69abf74aa3be3c0ee40ae07d66e1895b9ab09285a2f1192d562d2
```

the transcripts, their SHA-256 hashes and the signatures are as follows. All values are hexadecimal, and long values are wrapped.

**Without channel binding**

{align="left"}
```
router_transcript:
  002077616d702e617574682e63727970746f7369676e322e7369672e726f7574
  6572000b63727970746f7369676e320000000000206ed32739ff04a6074044ff
  0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8b000201adfc8bfe1d35616e6
  4dffbd900096f23b066f914c8c2ffbb66f6075b96e116d0020b05e6b8ad4d69a
  bf74aa3be3c0ee40ae07d66e1895b9ab09285a2f1192d562d20020b26c1f87c1
  3fc1da14997f1b5a71995dff8fbe0a62fae8473c7bdbd05bfb607d0000000000
  00
router_digest:
  4f8c352d7daa7bed65430c053a736a5ec31affe268be20b673d1aa56ca22bc0a
router_signature:
  9ebd3e7db286b74471e6dcf5c847cb658626c48b98994c03b4d02516c925e9b5
  092a671f8e19a6a0b3ed3a2b430f1b3ba45a2ec24466d8cebe9e4438382ccd09
client_transcript:
  002077616d702e617574682e63727970746f7369676e322e7369672e636c6965
  6e74000b63727970746f7369676e320000000000206ed32739ff04a6074044ff
  0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8b000201adfc8bfe1d35616e6
  4dffbd900096f23b066f914c8c2ffbb66f6075b96e116d0020b05e6b8ad4d69a
  bf74aa3be3c0ee40ae07d66e1895b9ab09285a2f1192d562d20020b26c1f87c1
  3fc1da14997f1b5a71995dff8fbe0a62fae8473c7bdbd05bfb607d0000000000
  00
client_digest:
  ed2e90d5fdcb2e450ff1550334bb6295fcca91ee913914908537207095bae1a8
client_signature:
  cd549b683d161377d1c113227324f401e207888c46511affdca5a6ed544edbf4
  102992dadc012a3d8cdac8bb327e6f6c5d7ab9becdfd3ccf8b61bf9d4b61910a
```

**With channel binding `tls-exporter`**

{align="left"}
```
channel_id:
  62e935ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff
router_transcript:
  002077616d702e617574682e63727970746f7369676e322e7369672e726f7574
  6572000b63727970746f7369676e32000c746c732d6578706f72746572002062
  e935ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff00
  206ed32739ff04a6074044ff0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8
  b000201adfc8bfe1d35616e64dffbd900096f23b066f914c8c2ffbb66f6075b9
  6e116d0020b05e6b8ad4d69abf74aa3be3c0ee40ae07d66e1895b9ab09285a2f
  1192d562d20020b26c1f87c13fc1da14997f1b5a71995dff8fbe0a62fae8473c
  7bdbd05bfb607d000000000000
router_digest:
  ba9d2f624c4a7bf562ef30f7c4c335e2b0e447df8805eaae6999ab03fd8ff7c2
router_signature:
  25967579d7ed1e1b91602bf4f41576bbd7cfb0df880a85458ea3680e23afddfe
  4fccf2e2a95fcb202c6d6677e27999effaf17569c731af2e216e13f886f1790a
client_transcript:
  002077616d702e617574682e63727970746f7369676e322e7369672e636c6965
  6e74000b63727970746f7369676e32000c746c732d6578706f72746572002062
  e935ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff00
  206ed32739ff04a6074044ff0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8
  b000201adfc8bfe1d35616e64dffbd900096f23b066f914c8c2ffbb66f6075b9
  6e116d0020b05e6b8ad4d69abf74aa3be3c0ee40ae07d66e1895b9ab09285a2f
  1192d562d20020b26c1f87c13fc1da14997f1b5a71995dff8fbe0a62fae8473c
  7bdbd05bfb607d000000000000
client_digest:
  ca9e3125d68c974564b839e94c591742c350037a02d3e3b17098c8d6b7a6e11a
client_signature:
  5d6a9b2d812c237abd5b8eb9a978da269bd7026ea2f88a6fe5158cd264811573
  f76ad80241d5e2116b12ef1abcec026ba7afcb12f3ac212a39cbd9d61df91b0e
```

**With channel binding `tls-unique`**

{align="left"}
```
channel_id:
  62e935ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff
router_transcript:
  002077616d702e617574682e63727970746f7369676e322e7369672e726f7574
  6572000b63727970746f7369676e32000a746c732d756e69717565002062e935
  ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff00206e
  d32739ff04a6074044ff0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8b000
  201adfc8bfe1d35616e64dffbd900096f23b066f914c8c2ffbb66f6075b96e11
  6d0020b05e6b8ad4d69abf74aa3be3c0ee40ae07d66e1895b9ab09285a2f1192
  d562d20020b26c1f87c13fc1da14997f1b5a71995dff8fbe0a62fae8473c7bdb
  d05bfb607d000000000000
router_digest:
  d9258ff1a23caccfda56fe972cc760ad9be4957a57cb414abd741303563df9de
router_signature:
  a22a1e66b3f8c8b80c4a74c479ce54f1055e919cb3dac70992638809de27e268
  40589bdf99f9b379d4d2479db618fd69f4a19408083e532dfb421d5011a07900
client_transcript:
  002077616d702e617574682e63727970746f7369676e322e7369672e636c6965
  6e74000b63727970746f7369676e32000a746c732d756e69717565002062e935
  ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff00206e
  d32739ff04a6074044ff0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8b000
  201adfc8bfe1d35616e64dffbd900096f23b066f914c8c2ffbb66f6075b96e11
  6d0020b05e6b8ad4d69abf74aa3be3c0ee40ae07d66e1895b9ab09285a2f1192
  d562d20020b26c1f87c13fc1da14997f1b5a71995dff8fbe0a62fae8473c7bdb
  d05bfb607d000000000000
client_digest:
  9f8f32d26a880c683d17243583bde060afa5c474cae700db0c90aa92b1570574
client_signature:
  e83845ba776cb8ef293ea58014e10f9b4072f895ea1b66b8ba3d7b05595fa9b1
  b72712ed7351ce2428ee403a95b73a68fd89cee8e8f0bfdae7a6f503a2b04406
```

**With channel binding `tls-exporter`, and the reserved fields**

This test vector is only for the encoding of the transcript. In the handshake, the fields `realm`, `authid` and `authrole` MUST be empty. The `authid` is an example for text which is not ASCII: it has 18 characters, and 19 bytes in UTF-8.

{align="left"}
```
realm:
  com.example.realm1
authid:
  jürgen@example.com
authrole:
  frontend
channel_id:
  62e935ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff
router_transcript:
  002077616d702e617574682e63727970746f7369676e322e7369672e726f7574
  6572000b63727970746f7369676e32000c746c732d6578706f72746572002062
  e935ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff00
  206ed32739ff04a6074044ff0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8
  b000201adfc8bfe1d35616e64dffbd900096f23b066f914c8c2ffbb66f6075b9
  6e116d0020b05e6b8ad4d69abf74aa3be3c0ee40ae07d66e1895b9ab09285a2f
  1192d562d20020b26c1f87c13fc1da14997f1b5a71995dff8fbe0a62fae8473c
  7bdbd05bfb607d0012636f6d2e6578616d706c652e7265616c6d3100136ac3bc
  7267656e406578616d706c652e636f6d000866726f6e74656e64
router_digest:
  6e29f19f01421033543c68150c1b0ea675b1abdf7a1602b673548805dd17ef2d
router_signature:
  f6ea436d504b0243a57953f88413d45d7dad1c25506163222519cbe817bbff2b
  680a4b83e87fb24cc17ee18699782bc49424ea86d3cc4c55f62963da03f88b03
client_transcript:
  002077616d702e617574682e63727970746f7369676e322e7369672e636c6965
  6e74000b63727970746f7369676e32000c746c732d6578706f72746572002062
  e935ae755f3d48f80d4d59f6121358c435722a67e859cc0caa8b539027f2ff00
  206ed32739ff04a6074044ff0b0e3bfc7c856bc9d5f1d25efc57363bda0af3a8
  b000201adfc8bfe1d35616e64dffbd900096f23b066f914c8c2ffbb66f6075b9
  6e116d0020b05e6b8ad4d69abf74aa3be3c0ee40ae07d66e1895b9ab09285a2f
  1192d562d20020b26c1f87c13fc1da14997f1b5a71995dff8fbe0a62fae8473c
  7bdbd05bfb607d0012636f6d2e6578616d706c652e7265616c6d3100136ac3bc
  7267656e406578616d706c652e636f6d000866726f6e74656e64
client_digest:
  3797a9ec8d70958a7098149269d28263ef4dd9339a2cd6cc24c929759ddee7c7
client_signature:
  17549d286a2c2b5426591f65ab4f5f5b1fc8045726cad4605170dab5e0e02891
  a0f21f70d39c78b27d0fa8dd07ea4094481a857327fc35df25521f1242f57d0e
```
