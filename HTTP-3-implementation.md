HTTP/3 is implemented by ourselves although Quiche has HTTP/3 implementation, because we want to have full control on this part.

# Session & Transaction

Unlike HTTP/1.x and HTTP/2, there is only `Http3Session` (no `Http3ClientTransaction`) at the moment because HTTP/3 is only supported on client side connections. `HQSession` is a super class for all HTTP sessions that runs on QUIC connection. HTTP/0.9 (`Http09Session`) is supported for test with other implementation. Although all sessions indirectly inherit `VConnection`, the interface between session and transaction varies because of characteristics of HTTP versions and underlying NetVConnection.

<img width="1282" alt="image" src="https://user-images.githubusercontent.com/153144/215621751-596bea6b-2ffc-49b5-aa2f-0eedd67cefc7.png">

Similarly, `HQTransaction` is a super class for all HTTP transactions that runs on QUIC Connection (or HTTP/3 session). HTTP/0.9 is supported for the same reason as `Http09Session`. All transactions inherit ProxyTransaction, and the interface between `HttpSM` and each transaction is `VConnection` (`VIO`).

<img width="922" alt="image" src="https://user-images.githubusercontent.com/153144/215620221-6dac97f7-46d1-438d-b4ef-2e4f0f119b3e.png">