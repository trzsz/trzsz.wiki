```
                +---------+                   +---------+
                | Server  |                   | Client  |
                +---------+                   +---------+
                     |                             |
                     | ::TRZSZ:TRANSFER:R:XXX      |
                     |---------------------------->|
                     |                             |
                     |                    #ACT:XXX |
                     |<----------------------------|
                     |                             |
                     | #CFG:XXX                    |
                     |---------------------------->|
                     |                             |
                     |                    #NUM:XXX |
                     |<----------------------------|
                     |                             |
                     | #SUCC:XXX                   |
                     |---------------------------->|
-------------------\ |                             |
| loop files begin |-|                             |
|------------------| |                             |
                     |                             |
                     |                   #NAME:XXX |
                     |<----------------------------|
                     |                             |
                     | #SUCC:XXX                   |
                     |---------------------------->|
                     |                             |
                     |                   #SIZE:XXX |
                     |<----------------------------|
                     |                             |
                     | #SUCC:XXX                   |
                     |---------------------------->|
                     |                             | ------------------\
                     |                             |-| loop data begin |
                     |                             | |-----------------|
                     |                             |
                     |                   #DATA:XXX |
                     |<----------------------------|
                     |                             |
                     | #SUCC:XXX                   |
                     |---------------------------->|
                     |                             | ----------------\
                     |                             |-| loop data end |
                     |                             | |---------------|
                     |                             |
                     |                    #MD5:XXX |
                     |<----------------------------|
                     |                             |
                     | #SUCC:XXX                   |
                     |---------------------------->|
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
Server->Client: ::TRZSZ:TRANSFER:R:XXX
Client->Server: #ACT:XXX
Server->Client: #CFG:XXX
Client->Server: #NUM:XXX
Server->Client: #SUCC:XXX
note left of Server: loop files begin
Client->Server: #NAME:XXX
Server->Client: #SUCC:XXX
Client->Server: #SIZE:XXX
Server->Client: #SUCC:XXX
note right of Client: loop data begin
Client->Server: #DATA:XXX
Server->Client: #SUCC:XXX
note right of Client: loop data end
Client->Server: #MD5:XXX
Server->Client: #SUCC:XXX
note left of Server: loop files end
Client->Server: #EXIT:XXX
```