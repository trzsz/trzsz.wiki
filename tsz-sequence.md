```
                +---------+                   +---------+
                | Server  |                   | Client  |
                +---------+                   +---------+
                     |                             |
                     | ::TRZSZ:TRANSFER:S:XXX      |
                     |---------------------------->|
                     |                             |
                     |                    #ACT:XXX |
                     |<----------------------------|
                     |                             |
                     | #CFG:XXX                    |
                     |---------------------------->|
                     |                             |
                     | #NUM:XXX                    |
                     |---------------------------->|
                     |                             |
                     |                   #SUCC:XXX |
                     |<----------------------------|
-------------------\ |                             |
| loop files begin |-|                             |
|------------------| |                             |
                     |                             |
                     | #NAME:XXX                   |
                     |---------------------------->|
                     |                             |
                     |                   #SUCC:XXX |
                     |<----------------------------|
                     |                             |
                     | #SIZE:XXX                   |
                     |---------------------------->|
                     |                             |
                     |                   #SUCC:XXX |
                     |<----------------------------|
                     |                             | ------------------\
                     |                             |-| loop data begin |
                     |                             | |-----------------|
                     |                             |
                     | #DATA:XXX                   |
                     |---------------------------->|
                     |                             |
                     |                   #SUCC:XXX |
                     |<----------------------------|
                     |                             | ----------------\
                     |                             |-| loop data end |
                     |                             | |---------------|
                     |                             |
                     | #MD5:XXX                    |
                     |---------------------------->|
                     |                             |
                     |                   #SUCC:XXX |
                     |<----------------------------|
  -----------------\ |                             |
  | loop files end |-|                             |
  |----------------| |                             |
                     |                             |
                     |                   #EXIT:XXX |
                     |<----------------------------|
                     |                             |
```


*Source code in [https://textart.io/sequence](https://textart.io/sequence)*:
```
object Server Client
Server->Client: ::TRZSZ:TRANSFER:S:XXX
Client->Server: #ACT:XXX
Server->Client: #CFG:XXX
Server->Client: #NUM:XXX
Client->Server: #SUCC:XXX
note left of Server: loop files begin
Server->Client: #NAME:XXX
Client->Server: #SUCC:XXX
Server->Client: #SIZE:XXX
Client->Server: #SUCC:XXX
note right of Client: loop data begin
Server->Client: #DATA:XXX
Client->Server: #SUCC:XXX
note right of Client: loop data end
Server->Client: #MD5:XXX
Client->Server: #SUCC:XXX
note left of Server: loop files end
Client->Server: #EXIT:XXX
```