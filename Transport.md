A *Transport* represents a bidirectional line of communication between two *Skywire Visors* (or *Transport Edges*). Skywire can use different implementations of a transport for different purposes. Currently `dmsg` is used for  communication with the control plane of the network. The `stcp` transport is the default transport for the data plane. Skywire supports custom transport implementations. 

Each *Transport* is represented as a unique 16 byte (128 bit) UUID value called the *Transport ID* and has a *Transport Type* that identifies a specific implementation of the *Transport*.
