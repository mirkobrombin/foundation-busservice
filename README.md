# busservice

D-Bus services for Foundation programs that run on one thread. It builds on the `dbus` package
for the wire protocol and on `linux` for the socket.

- `Connect` opens a bus socket, authenticates and says `Hello`. `Bus.Call` waits for the answer
  to a call and keeps what else arrives; `Bus.AwaitCall` waits for the next method call and
  returns nothing when the service is asked to end.
- `RequestName`, `ConnectionUser`, `NameHasOwner` and `Activatable` cover the bus calls a service
  makes.
- `Dial` connects like `Connect` and reports an unreachable socket the way godbus does.
  `Bus.Own` takes several names: it waits in the bus queue while another connection owns the
  first one and fails when any other is taken. `ReleaseName` gives a name back.
- `Introspection` writes the description of an object, `ParentNode` the one of a path above
  it, and `ChildNodes` the one of a path above several objects.
- `Values` holds properties; `ValueReply`, `ValuesReply` and `ChangedSignal` send them.
  `ReadOnlyProperties` answers `Get`, `GetAll` and `Set` for them as godbus's `prop` package
  does, with `PropertyError` for its bare errors.
- `Shape` builds a value of any D-Bus type from its signature, for a property (`Values.Shaped`),
  a reply (`ShapedReply`) or a signal (`ShapedSignal`). `DecodeShape` reads one out of a
  message, `ParseVariantText` out of GVariant text the way godbus `ParseVariant` reads it
  (`GoSignature` tells the signatures godbus takes), and
  `Shape.Printed` writes one with its dictionary entries sorted.
- `Bus.SendWith` and `Bus.AnswerWith` send a file descriptor along with a message, and
  `Bus.TakeDescriptor` takes the one that came with a message.
- `Bus.Subscribe` asks for signals; `Bus.Watch` and `Bus.Idle` let one loop wait for messages,
  other descriptors and a deadline together, and `Bus.WatchWritable` adds the moment a
  descriptor with output waiting can take more.
- `StartService` connects to the system bus, waiting for it early in the boot, and takes the
  service's name.
- `Object` tells where a call goes (`Route`), describes itself and the paths above it
  (`Described`) and answers for read-only properties (`ReadOnly`). `Bus.Answer` and
  `Bus.Announce` send what comes of it.
- `Exports` holds the objects of a service with several of them and routes calls to their
  interfaces as godbus routes the method tables a Go service exports (`Resolve`), answering
  paths above them with the steps below (`Children`).
- `TextReply`, `UnknownMethod`, `UnknownInterface`, `InvalidArguments`, `Failed`, `Refused`,
  `Denied` and `PeerReply` build the usual replies; `ErrorText` words an error reply as godbus
  does.
- `Authority` decides who may change the system: root, then polkit when it is there, then the
  members of the administrator groups. `PolkitQuestion` and `PolkitAnswer` ask polkit without
  waiting, so a service keeps serving while polkit waits for the user.

## Use

```
dependency busservice ^0.1.0 registry foundation
dependency dbus ^0.1.0 registry foundation
```

```foundation
import busservice
import dbus

fn serve() i32 {
    const opened = busservice.Connect("/run/dbus/system_bus_socket")
    var bus = match opened {
        Ok(found): found
        Err(error): {
            return 1
        }
    }
    if !bus.HoldTermination() return 1
    while true {
        const arrived = bus.AwaitCall()
        match arrived {
            None: {
                return 0
            }
            Some(call): {
                // A caller that went away needs no answer.
                discard bus.Send(busservice.UnknownMethod(call))
            }
        }
    }
    0
}
```

## License

MIT OR Apache-2.0.
