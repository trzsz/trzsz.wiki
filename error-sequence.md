* Server error with trace
```
                       +---------+                   +---------+
                       | Server  |                   | Client  |
                       +---------+                   +---------+
                            |                             |
                            | ::TRZSZ:TRANSFER:X:XXX      |
                            |---------------------------->|
                            |                             |
                            | ...                         |
                            |---------------------------->|
                            |                             |
                            |                         ... |
                            |<----------------------------|
--------------------------\ |                             |
| server error with trace |-|                             |
|-------------------------| |                             |
                            |                             |
                            | #FAIL:XXX                   |
                            |---------------------------->|
                            |                             |
```

* Server error without trace
```
                          +---------+                   +---------+
                          | Server  |                   | Client  |
                          +---------+                   +---------+
                               |                             |
                               | ::TRZSZ:TRANSFER:X:XXX      |
                               |---------------------------->|
                               |                             |
                               | ...                         |
                               |---------------------------->|
                               |                             |
                               |                         ... |
                               |<----------------------------|
-----------------------------\ |                             |
| server error without trace |-|                             |
|----------------------------| |                             |
                               |                             |
                               | #fail:XXX                   |
                               |---------------------------->|
                               |                             |
```

* Client error with trace
```
+---------+                   +---------+
| Server  |                   | Client  |
+---------+                   +---------+
     |                             |
     | ::TRZSZ:TRANSFER:X:XXX      |
     |---------------------------->|
     |                             |
     |                         ... |
     |<----------------------------|
     |                             |
     | ...                         |
     |---------------------------->|
     |                             | --------------------------\
     |                             |-| client error with trace |
     |                             | |-------------------------|
     |                             |
     |                   #FAIL:XXX |
     |<----------------------------|
     |                             |
```

* Client error without trace
```
+---------+                   +---------+
| Server  |                   | Client  |
+---------+                   +---------+
     |                             |
     | ::TRZSZ:TRANSFER:X:XXX      |
     |---------------------------->|
     |                             |
     |                         ... |
     |<----------------------------|
     |                             |
     | ...                         |
     |---------------------------->|
     |                             | -----------------------------\
     |                             |-| client error without trace |
     |                             | |----------------------------|
     |                             |
     |                   #fail:XXX |
     |<----------------------------|
     |                             |
```

*Source code in [https://textart.io/sequence](https://textart.io/sequence)*:
```
object Server Client
Server->Client: ::TRZSZ:TRANSFER:X:XXX
Server->Client: ...
Client->Server: ...
note left of Server: server error with trace
Server->Client: #FAIL:XXX

object Server Client
Server->Client: ::TRZSZ:TRANSFER:X:XXX
Server->Client: ...
Client->Server: ...
note left of Server: server error without trace
Server->Client: #fail:XXX

object Server Client
Server->Client: ::TRZSZ:TRANSFER:X:XXX
Client->Server: ...
Server->Client: ...
note right of Client: client error with trace
Client->Server: #FAIL:XXX

object Server Client
Server->Client: ::TRZSZ:TRANSFER:X:XXX
Client->Server: ...
Server->Client: ...
note right of Client: client error without trace
Client->Server: #fail:XXX
```