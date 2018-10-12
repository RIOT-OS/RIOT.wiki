The IETF and other organizations  provide open standards for application development on constrained devices. RIOT creates and assembles implementations of these standards. The table below gives an overview of what is available, including links into RIOT's documentation to learn more.

| Standard  | Notes |
| --------- | ----- |
| [CoAP](http://coap.technology/)  | CoAP is an HTTP-like application protocol. See the [[information page\|CoAP-Home]] to learn about RIOT's nanocoap and gcoap interfaces. |
| [Resource Directory](https://tools.ietf.org/html/draft-ietf-core-resource-directory-14)  | RD is a mechanism to publish and find resources provided by a server. See the documentation for the [simple](http://doc.riot-os.org/group__net__rdcli__simple.html) and [full](http://doc.riot-os.org/group__net__rdcli.html) client implementations, as well as example apps for each ([simple](https://github.com/RIOT-OS/RIOT/tree/master/examples/rdcli_simple), [full](https://github.com/RIOT-OS/RIOT/tree/master/examples/rdcli)).  |
| [CBOR](http://cbor.io/)  | CBOR is a binary, JSON-like data encoding. RIOT packages the [cn-cbor](http://doc.riot-os.org/group__pkg__cn-cbor.html) library. |
| LwM2M | LwM2M is a device management protocol from OMA. RIOT packages the Eclipse project's [Wakaama](http://doc.riot-os.org/group__pkg__wakaama.html) library. |