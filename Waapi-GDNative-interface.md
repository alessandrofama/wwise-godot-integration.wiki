| Return value | Function |
|-|-|
| bool | [connect_client](#connect-client)(String uri, unsigned int port) |
| bool | [is_client_connected](#is-client-connected)() |
| bool | [disconnect_client](#disconnect-client)() |
| Dictionary | [subscribe](#subscribe)(String uri, String options) |
| Dictionary | [subscribe_with_timeout](#subscribe-with-timeout)(String uri, String options, int timeoutMs) |
| Dictionary | [unsubscribe](#unsubscribe)(int subscriptionId) |
| Dictionary | [unsubscribe_with_timeout](#unsubscribe-with-timeout)(int subscriptionId, int timeoutMs) |
| Dictionary | [client_call](#client-call)(String uri, String args, String options) |
| Dictionary | [client_call_with_timeout](#client-call-with-timeout)(String uri, String args, String options, int timeoutMs) |
| String | [get_last_string](#get-last-string)() |

## Method descriptions

* bool **connect_client**(String uri, unsigned int port)<a name="connect-client"></a>

Connects the Waapi client at the given `uri` and `port`. The Wwise authoring application should be open and available at the given location and port in order for this call to succeed. Example:

```
var connectResult = Waapi.connect_client("127.0.0.1", 8080)

if connectResult:
   # Do something...
```

Returns `true` if connection succeeded.

***

* bool **connect_client**(String uri, unsigned int port)<a name="connect-client"></a>

Connects the Waapi client at the given `uri` and `port`. The Wwise authoring application should be open and available at the given location and port in order for this call to succeed. Example:

```
var connectResult = Waapi.connect_client("127.0.0.1", 8080)

if connectResult:
   # Do something...
```

Returns `true` if connection succeeded.
***