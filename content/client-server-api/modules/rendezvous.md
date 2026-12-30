
### Rendezvous Sessions

{{% added-in v="1.21" %}}

This module allows two devices to establish an ephemeral, bi-directional
communication session via a homeserver, over which they can exchange small
amounts of data. The name "rendezvous" is used because the session is the
designated place where the two devices meet.

A rendezvous session provides neither end-to-end confidentiality nor
authenticity by itself. Protocols which make use of a rendezvous session are
responsible for layering these properties on top of it where they are needed.
The [secure channel](#rendezvous-sessions-secure-channel) described below is
one such protocol.

Support for this module is optional for homeservers. A homeserver which does
not offer rendezvous sessions responds to the endpoints of this module with a
`404` HTTP status code and an `errcode` of `M_UNRECOGNIZED`, as it would for any
other endpoint that it does not implement.

#### Overview {id="rendezvous-sessions-overview"}

Suppose that Device A wants to establish communications with Device B. Device A
can do so by creating a *rendezvous session* via a call to
[`POST /_matrix/client/v1/rendezvous`](#post_matrixclientv1rendezvous) on an
appropriate homeserver. The response includes a *rendezvous ID* which, along
with the [base URL](#getwell-knownmatrixclient) of the homeserver, Device A
then shares with Device B by some out-of-band means.

The rendezvous ID points to a piece of arbitrary data on the homeserver, called
the *payload*, which is initially populated using the data from Device A's
`POST` request. The payload is a string of limited size.

Anyone who is able to reach the homeserver and who has the rendezvous ID,
whether that is Device A, Device B or a third party, can then *receive* the
payload by polling
[`GET /_matrix/client/v1/rendezvous/{rendezvousId}`](#get_matrixclientv1rendezvousrendezvousid),
and *send* a new payload using
[`PUT /_matrix/client/v1/rendezvous/{rendezvousId}/{txnId}`](#put_matrixclientv1rendezvousrendezvousidtxnid).
In this way, Device A and Device B can communicate by repeatedly inspecting and
updating the payload of the rendezvous session.

Note that a rendezvous session is not a channel over which two devices can send
a sequence of messages to each other, but rather a single shared mutable spot
whose contents can be inspected and overwritten by either party. Each
successful send replaces the previous payload entirely. The homeserver retains
no history of prior payloads, so once a new payload has been sent there is no
way to retrieve the previous one.

This has consequences for how clients use the session: a client cannot tell
from the session alone whether the payload that it sent has been received by
the other device, until the other device itself sends a new payload and the
client observes the change. This favours a "ping-pong" style of protocol, where
a device sends a message, waits for a reply, and only then sends its next
message. If a device needs to send several messages in a row without an
intervening reply, it could update the payload to contain a list of those
messages rather than overwriting it repeatedly. Alternatively, a protocol built
on top of the session could rely on some out-of-band signal that the other
device has read the payload.

The following is an example of how two devices might use a rendezvous session
on the homeserver at `https://matrix.example.com`:

1. Device A creates the session, supplying the initial payload, by sending
   `{"data": "Hello from A"}` to `POST /_matrix/client/v1/rendezvous`. The
   homeserver responds with
   `{"id": "abc-def-123-456", "sequence_token": "1", "expires_in_ms": 300000}`.
2. Device A shares the rendezvous ID `abc-def-123-456` and the base URL
   `https://matrix.example.com` with Device B out-of-band, for example by
   displaying them in a QR code which Device B scans.
3. Device A starts polling `GET /_matrix/client/v1/rendezvous/abc-def-123-456`.
   For as long as the response contains the `sequence_token` of `1`, Device A
   knows that no new payload has been sent.
4. Device B makes a request to
   `GET /_matrix/client/v1/rendezvous/abc-def-123-456` and receives
   `{"data": "Hello from A", "sequence_token": "1", "expires_in_ms": 240000}`.
5. Device B replies by sending `{"sequence_token": "1", "data": "Hello from B"}`
   to `PUT /_matrix/client/v1/rendezvous/abc-def-123-456/{txnId}`, using a newly
   generated transaction ID. The homeserver responds with
   `{"sequence_token": "2"}`. Device B then starts polling the session, waiting
   for the `sequence_token` to change from `2`.
6. The next time that Device A polls the session, it receives
   `{"data": "Hello from B", "sequence_token": "2", "expires_in_ms": 235000}`.
   The changed `sequence_token` tells it that this is a new payload.
7. Device A replies by sending
   `{"sequence_token": "2", "data": "Hello again from A"}` in a `PUT` request
   with a new transaction ID, to which the homeserver responds with
   `{"sequence_token": "3"}`. Device B then receives this payload the next time
   that it polls the session.

#### Sending payloads {id="rendezvous-sessions-sending-payloads"}

Each revision of the payload is identified by a `sequence_token`, which the
homeserver changes every time that a payload is successfully sent to the
session.

Every request to
[`PUT /_matrix/client/v1/rendezvous/{rendezvousId}/{txnId}`](#put_matrixclientv1rendezvousrendezvousidtxnid)
carries the `sequence_token` of the payload that the sending device last saw.
This is the one from the last `GET` response that it received or, for the
device that created the session, the one from the initial `POST` response. The
homeserver accepts the request only if that token still matches
the current revision of the payload, and otherwise rejects it with an
`M_CONCURRENT_WRITE` error. This prevents concurrent writes, and means that a
device which has fallen behind needs to receive the current payload before it
can send a new one.

Whether a client can recover from an `M_CONCURRENT_WRITE` error is determined
by the protocol which is layered on top of the rendezvous session. Where
recovery is permitted, the client can make a `GET` request to fetch the latest
payload and `sequence_token`, and then send again using a new transaction ID.

Each `PUT` request also carries a client-generated
[transaction ID](#transaction-identifiers) in its path, which the homeserver
uses to make retries idempotent. This allows a client which did not receive
the response to a request, and so does not know whether it succeeded, to safely
repeat the same request without first making a `GET` request.

A transaction ID identifies a single attempt to send rather than a payload: a
client which changes the `data` or `sequence_token` that it is sending MUST use
a new transaction ID. If a client re-uses a transaction ID from an earlier
request which succeeded, the homeserver returns the response to that earlier
request without considering the new request.

Unlike elsewhere in the Client-Server API, transaction IDs here are not scoped
to a single device. A rendezvous session is unauthenticated and is shared
between two devices, so a transaction ID is scoped to the rendezvous session as
a whole. Clients MUST therefore generate transaction IDs that are unlikely to
collide with those of the other device. For example, a random value of at least
128 bits is suitable whereas a counter starting at zero is not. A homeserver
which sees a colliding transaction ID will respond with the response that it
gave to the other device, and will silently discard the payload.

#### Expiry {id="rendezvous-sessions-expiry"}

A rendezvous session, and therefore its payload, only exists for a limited
period of time. The time remaining is communicated to clients via the
`expires_in_ms` property of the responses to
[`POST /_matrix/client/v1/rendezvous`](#post_matrixclientv1rendezvous) and
[`GET /_matrix/client/v1/rendezvous/{rendezvousId}`](#get_matrixclientv1rendezvousrendezvousid).
Once the session has expired, any further attempts to receive or send a payload
fail.

Either device can also end the session early by cancelling it with
[`DELETE /_matrix/client/v1/rendezvous/{rendezvousId}`](#delete_matrixclientv1rendezvousrendezvousid).

#### Authentication {id="rendezvous-sessions-authentication"}

Once a rendezvous session has been created, sending payloads to it, receiving
payloads from it and cancelling it do not require authentication. The two
devices are anonymous to the homeserver, and one of them will often have no
access token at all.

However, a homeserver MAY require authentication in order to *create* a
rendezvous session. Clients SHOULD therefore supply their access token when
making requests to
[`GET /_matrix/client/v1/rendezvous`](#get_matrixclientv1rendezvous) and
[`POST /_matrix/client/v1/rendezvous`](#post_matrixclientv1rendezvous) if they
have one for that homeserver.

Because authentication on those two endpoints is optional rather than absent, a
homeserver which receives a request to one of them with an access token that is
invalid or has expired MUST respond as it would for any endpoint that requires
authentication: with a `401` HTTP status code and the applicable
[common error code](#common-error-codes), such as `M_UNKNOWN_TOKEN`. The
homeserver MUST NOT instead treat such a request as if it had been made without
authentication. This allows a client to distinguish an access token which merely
needs [refreshing](#refreshing-access-tokens) from a homeserver policy which
does not permit it to create a rendezvous session, as the latter results in a
`create_available: false` response.

#### Client behaviour {id="rendezvous-sessions-client-behaviour"}

A client can check whether a homeserver offers rendezvous sessions, and whether
the client is permitted to create one there, by calling
[`GET /_matrix/client/v1/rendezvous`](#get_matrixclientv1rendezvous).

It is ultimately up to the client to decide which homeserver to use when
creating a rendezvous session. However, it is suggested that clients choose the
homeserver using the following order of preference:

1. If the client is already logged in, the homeserver that it is logged in to.
2. If the client is not logged in, but knows which homeserver the user wants to
   connect to, that homeserver.
3. Otherwise, a default homeserver.

A client MUST NOT send its access token to any homeserver other than its own.
Consequently, a homeserver that requires authentication in order to create a
rendezvous session cannot be used for that purpose by clients which do not have
an account on it.

Clients SHOULD handle the rendezvous session expiring or being cancelled at any
time.

#### Server behaviour {id="rendezvous-sessions-server-behaviour"}

##### Payload size

Homeservers MUST enforce a maximum size of 4096 bytes on the `data` of a
payload, rejecting requests that exceed it with a `413` HTTP status code and an
`errcode` of `M_TOO_LARGE`.

##### Sequence tokens

A `sequence_token` MUST comply with the
[opaque identifier grammar](/appendices/#opaque-identifiers).

Each successful send MUST produce a `sequence_token` that has not previously
been used by that rendezvous session, even if the `data` is the same as before.
This allows the two devices to distinguish between identical payloads sent by
either device.

A recommended implementation is the decimal representation of a counter, scoped
to the rendezvous session, which is incremented on each successful send. The
`sequence_token` is only used to detect concurrent writes and to identify a
particular revision of the payload, so it does not need to be unguessable.

##### Session lifetime

Homeservers MUST enforce a timeout on each rendezvous session, after which the
session expires. Once a session has expired or been cancelled, all requests to
receive from, send to or cancel the session MUST fail with a `404` HTTP status
code and an `errcode` of `M_NOT_FOUND`.

A session needs to last for long enough for the user to complete whatever
operation the devices are using it for, including any steps where they are
waiting for input from the user. When choosing a timeout, homeservers SHOULD
use a value of:

- at least 120 seconds, for usability.
- at most 300 seconds, for security.

{{% http-api spec="client-server" api="rendezvous" %}}

#### Security considerations {id="rendezvous-sessions-security-considerations"}

##### Denial of service

Because rendezvous sessions allow for the storage of arbitrary data, possibly
by unauthenticated requesters, it is possible to use them as a denial of
service attack surface.

As such, homeserver implementations and administrators might deem mitigations
such as the following to be appropriate:

- rate limiting of requests.
- limiting the number of concurrent sessions.
- limiting the number of transaction IDs that are remembered for each session,
  given that a normal exchange only needs a handful.

The maximum payload size also helps to limit the impact of such an attack.

##### Data exfiltration

Because rendezvous sessions allow for the storage of arbitrary data, it is
possible to use them to circumvent firewalls and other network security
measures.

Homeserver administrators might want to block their own production IP addresses
from being able to make requests to the endpoints of this module, in order to
avoid attackers using a rendezvous session as a dead-drop for exfiltrating
data.

##### Unsafe content {id="rendezvous-sessions-unsafe-content"}

Because requests to send and receive payloads are not authenticated, it is
possible for an attacker to use a rendezvous session to distribute malicious
content. This could lead to reputational problems for the domain or IP
addresses of the homeserver, as well as potentially causing harm to users.

This is mitigated by:

- the low maximum size of a payload.
- the payload being restricted to a string.
- rendezvous sessions being short-lived.
- homeservers using the `Sec-Fetch-*` request headers to avoid returning the
  payload when a web browser has navigated to the URL of a session, as
  described in
  [`GET /_matrix/client/v1/rendezvous/{rendezvousId}`](#get_matrixclientv1rendezvousrendezvousid).

#### Secure channel {id="rendezvous-sessions-secure-channel"}

A rendezvous session provides no confidentiality or authenticity: the
homeserver, and anyone else who has the rendezvous ID and the base URL of the
homeserver, can read and replace the payload. This section describes how two
devices can establish a *secure channel* on top of a rendezvous session, when
one of them displays a
[QR code of type `0x03`](/appendices/#qr-codes-for-logging-in-a-new-device)
which is scanned by the other.

The two devices are referred to as:

- Device G: the device which generates and displays the QR code.
- Device S: the device which scans the QR code.

Either device can be the existing device which is already logged in, with the
other being the new device which wishes to log in.

The secure channel uses [HPKE](https://www.rfc-editor.org/rfc/rfc9180) in
[base mode](https://www.rfc-editor.org/rfc/rfc9180.html#name-hpke-modes), with
the following algorithms:

| Function | Algorithm                                                                                             |
|----------|-------------------------------------------------------------------------------------------------------|
| KEM      | DHKEM(X25519, HKDF-SHA256)                                                                            |
| KDF      | HKDF-SHA256                                                                                           |
| AEAD     | ChaCha20-Poly1305, as specified by [RFC 8439](https://datatracker.ietf.org/doc/html/rfc8439#section-2.8) |

These algorithms are not negotiated between the two devices. They are implied
by the [type of the QR code](/appendices/#qr-code-types).

HPKE in base mode has two limitations which the secure channel works around:

- The device which sends the first message, Device S, is not authenticated,
  so the device which receives it, Device G, has no assurance as to who sent
  it. The secure channel relies on both devices being physically present with
  the user, who confirms out-of-band that both devices are in the correct
  state by entering a code shown by Device S into Device G.
- HPKE only defines encryption in one direction. To allow Device G to encrypt
  payloads to Device S, the secure channel uses the scheme for the
  [encapsulation of responses](https://www.rfc-editor.org/rfc/rfc9458#name-encapsulation-of-responses)
  from Oblivious HTTP.

The secure channel is bound to a specific rendezvous session by including the
base URL of the homeserver, the rendezvous ID and a `sequence_token` as
additional authenticated data whenever a payload is encrypted or decrypted.

##### Notation {id="secure-channel-notation"}

In this section:

- `Encap()`, `Decap()`, `KeySchedule<ROLE>()`, `Context<ROLE>()`,
  `SetupBaseS()`, `SetupBaseR()`, `Seal()`, `Open()` and `Export()` are the
  functions of those names from the HPKE RFC, instantiated with the algorithms
  given above.
- `X || Y` is the concatenation of the byte sequences `X` and `Y`.
- A string in double quotes, such as `"MATRIX_QR_CODE_LOGIN"`, is the sequence
  of bytes which encodes that string as ASCII.
- `UnpaddedBase64(X)` is the encoding of the byte sequence `X` as
  [unpadded Base64](/appendices/#unpadded-base64).
- `random(N)` is a sequence of `N` bytes generated by a cryptographically
  secure random number generator.
- `HKDF_SHA256(Ikm, Info, salt=Salt, size=N)` is the first `N` bytes of the
  output of HKDF, as specified by
  [RFC 5869](https://datatracker.ietf.org/doc/html/rfc5869), using SHA-256 as
  the hash, `Ikm` as the input keying material, `Salt` as the salt and `Info`
  as the info.
- `EncodeStringAsBytes8(String)` is the following sequence of bytes:
  - one byte indicating the length in bytes of `String` as a UTF-8 string
  - `String` encoded as a UTF-8 string

  For example, `EncodeStringAsBytes8("abcdef")` is the bytes `0x06`, `0x61`,
  `0x62`, `0x63`, `0x64`, `0x65`, `0x66`.

##### Additional authenticated data {id="secure-channel-aad"}

Every call to `Seal()` and `Open()`, both while the secure channel is being
established and afterwards, uses additional authenticated data of the following
form:

```nohighlight
Aad := EncodeStringAsBytes8(BaseUrl) || EncodeStringAsBytes8(RendezvousId) || EncodeStringAsBytes8(SequenceToken)
```

`BaseUrl` is the base URL of the homeserver, exactly as it is encoded in the QR
code. Neither device is permitted to normalise it before using it in the
additional authenticated data, for example by adding or removing a trailing
`/`, changing the case of the host, or adding or removing a default port. Doing
so would cause the two devices to compute different values, and the
establishment of the secure channel to fail. A device can normalise a separate
copy of the base URL for the purpose of constructing request URLs.

`RendezvousId` is the ID of the rendezvous session.

`SequenceToken` is the `sequence_token` of the payload which is being replaced
in the rendezvous session:

- when sending, it is the `sequence_token` which the sender includes in the
  body of its `PUT` request.
- when receiving, it is the `sequence_token` which the receiver held before the
  `GET` request which returned the new payload.

Because a send is only accepted by the homeserver if its `sequence_token`
matches that of the current payload, these two values are the same. Each
payload is therefore bound to one position in the sequence of payloads of the
session, and cannot be replayed or reordered within it.

Note that this is not simply the `sequence_token` from the last `GET` request
which the sender made. For example, if Device G sends two payloads in a row,
the second is bound to the `sequence_token` which was returned by the `PUT`
request for the first.

The base URL cannot be longer than 255 bytes, as it could not otherwise be
encoded in the QR code. The rendezvous ID and `sequence_token` comply with the
[opaque identifier grammar](/appendices/#opaque-identifiers), and so are also
never longer than 255 bytes.

##### Establishing the secure channel {id="secure-channel-establishment"}

The secure channel is established using the following steps. While doing so,
both devices MUST follow the
[fail-closed behaviour](#secure-channel-fail-closed-behaviour) described below.

###### 1. Ephemeral key pair generation {id="secure-channel-step-1"}

Both devices generate an ephemeral Curve25519 key pair:

- Device G generates `(Gp, Gs)`, where `Gp` is its public key and `Gs` is its
  private key.
- Device S generates `(Sp, Ss)`, where `Sp` is its public key and `Ss` is its
  private key.

In practice, the key pair of Device S is the ephemeral key pair which is
generated internally by the `Encap()` function in
[step 4](#secure-channel-step-4), so an implementation does not need to
generate it separately.

###### 2. Device G creates the rendezvous session {id="secure-channel-step-2"}

Device G creates a rendezvous session with an empty payload, by sending
`{"data": ""}` to
[`POST /_matrix/client/v1/rendezvous`](#post_matrixclientv1rendezvous). It
notes the `id` and `sequence_token` from the response.

###### 3. Device G displays the QR code {id="secure-channel-step-3"}

Device G displays a
[QR code of type `0x03`](/appendices/#qr-codes-for-logging-in-a-new-device)
which encodes:

- its intent, which says whether it is a new device which wishes to log in, or
  an existing device which wishes to facilitate the login of a new device.
- its public key `Gp`.
- the ID of the rendezvous session.
- the base URL of the homeserver on which the rendezvous session was created.

Device S scans and parses the QR code to obtain these values. At this point
Device S should check that the intent matches what the user has asked to do on
Device S.

###### 4. Device S sends the `LoginInitiateMessage` {id="secure-channel-step-4"}

Device S first makes a request to
[`GET /_matrix/client/v1/rendezvous/{rendezvousId}`](#get_matrixclientv1rendezvousrendezvousid)
to obtain the current `sequence_token` of the rendezvous session. Because
Device G created the session with an empty payload, the `data` which is
returned is expected to be empty. If it is not, then a third party has already
written to the session and Device S MUST abort.

Device S then establishes the sending side of the secure channel. It computes a
shared secret using the
[`Encap()`](https://www.rfc-editor.org/rfc/rfc9180.html#name-dh-based-kem-dhkem)
function with `Gp` as the public key of the recipient, and uses it to
initialise an
[HPKE encryption context](https://www.rfc-editor.org/rfc/rfc9180.html#name-encryption-and-decryption),
`Context_DeviceS_Send`:

```nohighlight
(SharedSecret, Sp) := Encap(Gp)

Context_DeviceS_Send := KeySchedule<S>(mode=0x00, shared_secret=SharedSecret, info="MATRIX_QR_CODE_LOGIN")
```

This is equivalent to
`(Sp, Context_DeviceS_Send) := SetupBaseS(Gp, info="MATRIX_QR_CODE_LOGIN")`.

The ephemeral key pair which is generated by `Encap()` is `(Sp, Ss)`, and so
the encapsulated key which it returns is `Sp`. Device S discards `Ss`. Note
that `SharedSecret` is the output of the KEM, and not the raw output of the
X25519 function.

Device S then constructs the `LoginInitiateMessage`, which Device G can use to
confirm that it has derived the same keys:

```nohighlight
TaggedCiphertext := Context_DeviceS_Send.Seal(Aad, "MATRIX_QR_CODE_LOGIN_INITIATE")

LoginInitiateMessage := UnpaddedBase64(Sp || TaggedCiphertext)
```

The `SequenceToken` in the [`Aad`](#secure-channel-aad) is the one which was
returned by the `GET` request above.

Finally, Device S sends the `LoginInitiateMessage` as the `data` of a request
to
[`PUT /_matrix/client/v1/rendezvous/{rendezvousId}/{txnId}`](#put_matrixclientv1rendezvousrendezvousidtxnid),
with the `sequence_token` from its `GET` request, and notes the new
`sequence_token` from the response. If the homeserver rejects the request with
an `M_CONCURRENT_WRITE` error then Device S MUST abort, rather than receiving
the latest payload and sending again.

###### 5. Device G responds with the `LoginOkMessage` {id="secure-channel-step-5"}

Device G polls the rendezvous session using `GET` requests until it receives a
new payload, which it attempts to process as a `LoginInitiateMessage`.

It first establishes the receiving side of the secure channel. It decodes the
payload to obtain `Sp`, computes the shared secret using the
[`Decap()`](https://www.rfc-editor.org/rfc/rfc9180.html#name-dh-based-kem-dhkem)
function with `Sp` as the encapsulated key and `Gs` as the private key of the
recipient, and initialises an HPKE encryption context,
`Context_DeviceG_Receive`:

```nohighlight
# Sp is the first 32 bytes of the decoded payload, and the remainder is the TaggedCiphertext
(Sp, TaggedCiphertext) := Unpack(LoginInitiateMessage)

SharedSecret := Decap(Sp, Gs)

Context_DeviceG_Receive := KeySchedule<R>(mode=0x00, shared_secret=SharedSecret, info="MATRIX_QR_CODE_LOGIN")
```

This is equivalent to
`Context_DeviceG_Receive := SetupBaseR(Sp, Gs, info="MATRIX_QR_CODE_LOGIN")`.

Device G then discards `Gs`, and decrypts and authenticates the message:

```nohighlight
Plaintext := Context_DeviceG_Receive.Open(Aad, TaggedCiphertext)
```

The `SequenceToken` in the [`Aad`](#secure-channel-aad) is the one which was
returned by the `POST` request in [step 2](#secure-channel-step-2).

If the payload cannot be parsed as a `LoginInitiateMessage`, if `Open()` fails,
or if `Plaintext` is not `"MATRIX_QR_CODE_LOGIN_INITIATE"`, then Device G MUST
abort. This applies to the first new payload which Device G receives, whatever
it is: Device G MUST NOT skip over a payload which it cannot open and wait for
another.

Device G then establishes the sending side of the secure channel. It derives a
second HPKE encryption context, `Context_DeviceG_Send`, using a secret which is
exported from `Context_DeviceG_Receive`:

```nohighlight
Secret := Context_DeviceG_Receive.Export("MATRIX_QR_CODE_LOGIN_RESPONSE", 32)

ResponseNonce := random(32)
Salt := Sp || ResponseNonce

AeadKey := HKDF_SHA256(Secret, "key", salt=Salt, size=32)
AeadNonce := HKDF_SHA256(Secret, "nonce", salt=Salt, size=12)
ExporterSecret := 32 bytes with the value 0x00

Context_DeviceG_Send := Context<S>(AeadKey, AeadNonce, 0, ExporterSecret)
```

{{% boxes/warning %}}
The `Export()` function of `Context_DeviceG_Send`, and of the corresponding
`Context_DeviceS_Receive`, MUST NOT be used as these contexts are initialised
with a dummy exporter secret. Other than this, they support encryption and
decryption in the same way as the other contexts.
{{% /boxes/warning %}}

Device G then constructs the `LoginOkMessage`:

```nohighlight
TaggedCiphertext := Context_DeviceG_Send.Seal(Aad, "MATRIX_QR_CODE_LOGIN_OK")

LoginOkMessage := UnpaddedBase64(ResponseNonce || TaggedCiphertext)
```

The `SequenceToken` in the [`Aad`](#secure-channel-aad) is the one which was
returned by the `GET` request which returned the `LoginInitiateMessage`.

Finally, Device G sends the `LoginOkMessage` as the `data` of a `PUT` request to
the rendezvous session, with the `sequence_token` from the `GET` request which
returned the `LoginInitiateMessage`, and notes the new `sequence_token` from
the response. If the homeserver rejects the request with an
`M_CONCURRENT_WRITE` error then Device G MUST abort.

Having discarded `Gs`, Device G is unable to process a further
`LoginInitiateMessage`. It MUST NOT retain `Gs` in order to do so.

###### 6. Device S verifies the `LoginOkMessage` {id="secure-channel-step-6"}

Device S polls the rendezvous session using `GET` requests until it receives a
new payload, which it attempts to process as a `LoginOkMessage`.

It establishes the receiving side of the secure channel by deriving the HPKE
encryption context `Context_DeviceS_Receive`, which corresponds to
`Context_DeviceG_Send`:

```nohighlight
# ResponseNonce is the first 32 bytes of the decoded payload, and the remainder is the TaggedCiphertext
(ResponseNonce, TaggedCiphertext) := Unpack(LoginOkMessage)

Secret := Context_DeviceS_Send.Export("MATRIX_QR_CODE_LOGIN_RESPONSE", 32)
Salt := Sp || ResponseNonce

AeadKey := HKDF_SHA256(Secret, "key", salt=Salt, size=32)
AeadNonce := HKDF_SHA256(Secret, "nonce", salt=Salt, size=12)
ExporterSecret := 32 bytes with the value 0x00

Context_DeviceS_Receive := Context<R>(AeadKey, AeadNonce, 0, ExporterSecret)
```

It then decrypts and authenticates the message:

```nohighlight
Plaintext := Context_DeviceS_Receive.Open(Aad, TaggedCiphertext)
```

The `SequenceToken` in the [`Aad`](#secure-channel-aad) is the one which was
returned by the `PUT` request in [step 4](#secure-channel-step-4).

If the payload cannot be parsed as a `LoginOkMessage`, if `Open()` fails, or if
`Plaintext` is not `"MATRIX_QR_CODE_LOGIN_OK"`, then Device S MUST abort. As
with Device G, this applies to the first new payload which Device S receives
after its `PUT` request: Device S MUST NOT skip over a payload which it cannot
open and wait for another.

Otherwise, Device S calculates a two digit `CheckCode` in the range 10 to 99,
using the
[`Export()`](https://www.rfc-editor.org/rfc/rfc9180.html#hpke-export) function
of `Context_DeviceS_Send`:

```nohighlight
CheckBytes := Context_DeviceS_Send.Export("MATRIX_QR_CODE_LOGIN_CHECKCODE" || Gp || Sp, 2)

CheckCode := NumToString((CheckBytes[0] % 9) + 1) || NumToString(CheckBytes[1] % 10)
```

where `NumToString(N)` is the decimal digit which represents `N`.

Device S then indicates to the user that a secure connection has been
established, and that the `CheckCode` is to be entered on the other device when
prompted. For example: "Secure connection established. Enter the code 47 on
your other device."

{{% boxes/rationale %}}
It is this step which establishes the security of the scheme. Device S knows
that it has the public key of Device G, because it obtained it by scanning the
QR code. If it is able to decrypt and verify the `LoginOkMessage`, it therefore
knows that:

- the message was received from Device G without having been tampered with, as
  nobody other than the two devices can derive the secret which is needed to
  encrypt it.
- Device G has received the correct public key for Device S, as the message
  would otherwise have been encrypted using a different key.

Device S therefore knows that both devices have the correct public key for the
other device, and so that the channel is secure.
{{% /boxes/rationale %}}

###### 7. Out-of-band confirmation {id="secure-channel-step-7"}

{{% boxes/warning %}}
This step is crucial to the security of the scheme, as it is what overcomes the
lack of authentication of Device S.
{{% /boxes/warning %}}

Device G asks the user to enter the `CheckCode` which is being displayed by
Device S. It compares the code which the user enters with the `CheckCode` which
it calculates itself:

```nohighlight
CheckBytes := Context_DeviceG_Receive.Export("MATRIX_QR_CODE_LOGIN_CHECKCODE" || Gp || Sp, 2)

CheckCode := NumToString((CheckBytes[0] % 9) + 1) || NumToString(CheckBytes[1] % 10)
```

If the two match, then the secure channel is established.

Device G MUST NOT send to the rendezvous session after it has sent the
`LoginOkMessage` until the user has entered a matching `CheckCode`. This only
restricts sending. Device S has already verified the channel in
[step 6](#secure-channel-step-6) and can send as soon as it has done so, and
Device G can receive such a payload while it is still waiting for the
`CheckCode`.

{{% boxes/rationale %}}
The purpose of having the user enter a code is to ensure that they have
actually looked at their other device, rather than just choosing to continue,
and that Device S has been able to determine that the channel is secure.

The value of the code is not significant from a cryptographic point of view, so
it is acceptable that the digits are not all equally likely to appear. The
first digit is never `0`, in order to avoid the user being unsure about whether
to enter a leading zero.

This requirement is also what allows Device G to send twice in a row, first the
`LoginOkMessage` and then its first payload after the secure channel is
established, without the first being lost. A `CheckCode` can only be shown by a
Device S which has already opened the `LoginOkMessage`, so by the time that
Device G is permitted to send again, Device S has received it.
{{% /boxes/rationale %}}

###### Example {id="secure-channel-example"}

The following shows the requests which are made while establishing a secure
channel. The paths of the requests are relative to `/_matrix/client/v1`.

```nohighlight
 +----------+                      +------------+                      +----------+
 | Device G |                      | Homeserver |                      | Device S |
 +----------+                      +------------+                      +----------+
       |                                  |                                  |
       | 1. Generates (Gp, Gs)            |                                  |
       |                                  |                                  |
       | 2. POST /rendezvous              |                                  |
       |    {"data": ""}                  |                                  |
       |--------------------------------->|                                  |
       | {"id": "abc-def",                |                                  |
       |  "sequence_token": "1", ...}     |                                  |
       |<---------------------------------|                                  |
       |                                  |                                  |
       | 3. Displays a QR code containing Gp, the rendezvous ID              |
       |    and the base URL, which is scanned by Device S                   |
       |- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - >|
       |                                  |                                  |
       |                                  | 4. GET /rendezvous/abc-def       |
       |                                  |<---------------------------------|
       |                                  | {"data": "",                     |
       |                                  |  "sequence_token": "1", ...}     |
       |                                  |--------------------------------->|
       |                                  |                                  |
       |                                  | PUT /rendezvous/abc-def/txnS1    |
       |                                  | {"sequence_token": "1",          |
       |                                  |  "data": LoginInitiateMessage}   |
       |                                  |<---------------------------------|
       |                                  | {"sequence_token": "2"}          |
       |                                  |--------------------------------->|
       |                                  |                                  |
       | 5. GET /rendezvous/abc-def       |                                  |
       |--------------------------------->|                                  |
       | {"data": LoginInitiateMessage,   |                                  |
       |  "sequence_token": "2", ...}     |                                  |
       |<---------------------------------|                                  |
       |                                  |                                  |
       | PUT /rendezvous/abc-def/txnG1    |                                  |
       | {"sequence_token": "2",          |                                  |
       |  "data": LoginOkMessage}         |                                  |
       |--------------------------------->|                                  |
       | {"sequence_token": "3"}          |                                  |
       |<---------------------------------|                                  |
       |                                  |                                  |
       |                                  | 6. GET /rendezvous/abc-def       |
       |                                  |<---------------------------------|
       |                                  | {"data": LoginOkMessage,         |
       |                                  |  "sequence_token": "3", ...}     |
       |                                  |--------------------------------->|
       |                                  |                                  |
       |                                  |           Displays the CheckCode |
       |                                  |                                  |
       | 7. User enters the CheckCode     |                                  |
       |                                  |                                  |
```

##### Fail-closed behaviour {id="secure-channel-fail-closed-behaviour"}

While the secure channel is being established, each device sends to the
rendezvous session exactly once after the session has been created: Device S in
[step 4](#secure-channel-step-4) and Device G in
[step 5](#secure-channel-step-5). Neither device has any other reason to send,
and each waits for exactly one payload from the other. Any deviation from this
pattern is indistinguishable from a third party who knows the rendezvous ID
sending to the session. A device MUST NOT attempt to tell the two apart, for
example by assuming that the other device is merely faulty, and MUST fail
closed rather than attempt to recover.

Device S MUST abort if:

- the `GET` request which it makes at the start of
  [step 4](#secure-channel-step-4) returns `data` which is not empty.
- its `PUT` request in [step 4](#secure-channel-step-4) is rejected with an
  `M_CONCURRENT_WRITE` error.
- the first new payload which it receives after
  [step 4](#secure-channel-step-4) is not a `LoginOkMessage` which opens
  successfully under `Context_DeviceS_Receive` with the expected additional
  authenticated data and plaintext.

Device G MUST abort if:

- the first new payload which it receives after
  [step 2](#secure-channel-step-2) is not a `LoginInitiateMessage` which opens
  successfully under `Context_DeviceG_Receive` with the expected additional
  authenticated data and plaintext.
- its `PUT` request in [step 5](#secure-channel-step-5) is rejected with an
  `M_CONCURRENT_WRITE` error.
- having accepted a `LoginInitiateMessage`, it receives a further payload which
  does not open under `Context_DeviceG_Receive`, including a second
  `LoginInitiateMessage`.

Device G MUST accept at most one `LoginInitiateMessage` for each rendezvous
session.

A new payload is one whose `sequence_token` differs from the one which the
device held: for Device G, the one which was returned by the `POST` request in
[step 2](#secure-channel-step-2), and for Device S, the one which was returned
by its `PUT` request in [step 4](#secure-channel-step-4). A `GET` request which
returns the payload that the device itself sent, with the same
`sequence_token`, has not returned a new payload.

The conditions above concern the content of the rendezvous session, and not the
transport. A `GET` or `PUT` request which fails with a `429` or `5xx` HTTP
status code, a network error or a timeout says nothing about who has sent to
the session, and MUST NOT be treated as a deviation from the expected pattern.
The device should retry until it gets a definitive response or the session
expires. A `PUT` request which is retried MUST reuse the same transaction ID,
`sequence_token` and `data`. In particular, the original ciphertext MUST be
reused rather than being sealed again, since each call to `Seal()` advances the
sequence number of the HPKE encryption context.

A client which receives an `M_CONCURRENT_WRITE` error is not permitted to
[recover](#rendezvous-sessions-sending-payloads) by receiving the latest
payload and sending again while the secure channel is being established.
Sending again cannot succeed: the additional authenticated data binds each
payload to the `sequence_token` of the payload which it replaces, and the other
device opens it using the `sequence_token` which it last held, so a payload
which is sent again after an intervening send will not open.

To abort, a device MUST stop the process and discard all of the key material
which it has derived for the session, and SHOULD cancel the rendezvous session
using
[`DELETE /_matrix/client/v1/rendezvous/{rendezvousId}`](#delete_matrixclientv1rendezvousrendezvousid)
so that the other device also fails promptly. It should inform the user that
the attempt failed, and can offer to start again. A new attempt MUST use a new
rendezvous session and new ephemeral key pairs, since an attacker might know
`Gp` and the rendezvous ID. The existing rendezvous session MUST NOT be reused.

A device cannot rely on the other device having been notified that it has
aborted, as a homeserver which is under the control of an attacker could
suppress the cancellation of the session. This is why
[step 7](#secure-channel-step-7) requires the user to act on Device G.

The same principle applies once the secure channel has been established: a
payload which cannot be opened under the receiving context is indistinguishable
from one which was sent by a third party, whether or not the other device is in
fact at fault, and the device MUST abort.

##### Using the secure channel {id="secure-channel-secure-operations"}

Once it has been established, the secure channel offers two operations,
`SecureSend` and `SecureReceive`, which wrap sending to and receiving from the
rendezvous session in order to securely exchange data between the two devices.

The HPKE encryption context which is used depends on the device and on the
operation:

| Device   | `SecureSend`           | `SecureReceive`           |
|----------|------------------------|---------------------------|
| Device G | `Context_DeviceG_Send` | `Context_DeviceG_Receive` |
| Device S | `Context_DeviceS_Send` | `Context_DeviceS_Receive` |

Every call to `Seal()` and `Open()` uses the
[additional authenticated data](#secure-channel-aad) described above.

##### Security considerations {id="secure-channel-security-considerations"}

The following considers an attacker who:

- might be present when the QR code is scanned, and so be able to scan it
  themselves.
- has full control over the network, and so is able to observe and modify all
  traffic.
- controls the homeserver on which the rendezvous session is created.

###### Replay protection {id="secure-channel-replay-protection"}

Because the ephemeral key pairs are discarded immediately after they have been
used, each secure channel derives a unique secret, and so payloads from an
earlier secure channel cannot be replayed.

Within a secure channel, the replay of a payload is prevented by the nonces of
the HPKE encryption contexts, which are derived from a sequence number. The
replay of the `LoginInitiateMessage` is rendered useless by the random
`ResponseNonce` which is mixed into the derivation of `Context_DeviceG_Send`.

###### Attacker who has not seen the QR code {id="secure-channel-attacker-without-qr-code"}

An attacker who has control over the network, but who was not present when the
QR code was scanned, cannot establish a secure channel with Device G as they are
unable to obtain `Gp`.

###### Attacker who has seen the QR code {id="secure-channel-attacker-with-qr-code"}

Because Device G has no way of authenticating Device S, an attacker who was
present when the QR code was scanned can learn `Gp` and attempt to impersonate
Device S:

- In [step 4](#secure-channel-step-4), the attacker can replace the
  `LoginInitiateMessage` from Device S with one of their own which contains
  their own public key, or can send their own `LoginInitiateMessage` to the
  rendezvous session before or after Device S does.
- In [step 5](#secure-channel-step-5), Device G cannot distinguish the
  `LoginInitiateMessage` of the attacker from a genuine one. If it accepts that
  of the attacker, then it responds with a `LoginOkMessage` which only the
  attacker can open. The
  [fail-closed behaviour](#secure-channel-fail-closed-behaviour) ensures that
  Device G accepts at most one `LoginInitiateMessage`, so it cannot be made to
  respond to both the attacker and Device S. A `LoginInitiateMessage` which is
  sent by the attacker after a genuine exchange causes Device G to abort,
  rather than to derive a second set of keys for the public key of the
  attacker.
- In [step 6](#secure-channel-step-6), Device S fails closed: either its `PUT`
  request was rejected with an `M_CONCURRENT_WRITE` error, or the first new
  payload which it receives is not a `LoginOkMessage` which it can open. It
  aborts, informs the user, and never displays a `CheckCode`.
- [Step 7](#secure-channel-step-7) acts as the backstop. Device G does not send
  anything further to the rendezvous session until the user enters a
  `CheckCode`, which is only displayed by a Device S that has verified the
  channel. The user has no code to enter, and so has to cancel the process on
  Device G.

If Device G were instead to process a second `LoginInitiateMessage`, an
attacker who sent one after the genuine one would cause Device G to calculate a
`CheckCode` for the key of the attacker. The user, copying the `CheckCode`
shown by the genuine Device S, would then enter a matching code about one time
in 90.
