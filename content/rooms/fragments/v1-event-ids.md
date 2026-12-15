An event has exactly one event ID. Event IDs in this room version have the
format:

    $opaque_id:domain

where `domain` is the [server name](/appendices/#server-name) of the homeserver
which created the room, and `opaque_id` is a locally-unique string.

The domain is used only for namespacing to avoid the risk of clashes of
identifiers between different homeservers. There is no implication that the
room or event in question is still available at the corresponding homeserver.

The lexicographical ordering for event IDs uses the order defined by US-ASCII.
This matches event IDs frequently appearing in URIs
([RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986#section-2)),
which are also based on US-ASCII.
For example: `.` < `/` < `0` < `9` < `:` < `A` < `Z` < `a` < `z`.
