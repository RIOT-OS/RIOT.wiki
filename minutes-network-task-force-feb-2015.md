# Minutes from face-to-face meeting @ FU Berlin on February 5-6, 2015

|  | Names |
| -------------------|------|
| Local participants | Hauke Petersen (FU Berlin)|
|  | Martine Lenders (FU Berlin)|
|  | Ludwig Ortmann (FU Berlin)|
|  | Thomas Eichinger (FU Berlin)|
|  | Cenk Gündoğan (FU Berlin)|
|  | Jonas Remmert (PHYTEC)|Emmanuel Baccelli (INRIA)
|  | Emmanuel Baccelli (INRIA)*, partly*|
|  | Lotte Steenbrink (HAW Hamburg)|
|  | Peter Kietzmann (HAW Hamburg)|
| Remote participants | Oleg Hahm (INRIA)  |
|  | Emmanuel Baccelli (INRIA)*, partly*|
|  | Martin Landsmann (HAW Hamburg)*, partly*|
|  | Arvid Picciani (Airfy)*, partly*|
|  | Jan Wagner*, partly*|
| Minute taker | Peter Kietzmann *(05.02.15 only)* |
| IRC scriber | TODO |

## Agenda 
 - optimizations to the netdev interface
 - optimizations to the netapi interface
 - analysis of possible data loss using netapi in its current state
 - how to pass data/headers/packets around the stack
 - possible generalization and/or quotas in the packet buffer
 - concepts of global protocol/module list and global protocol handler registry
 - API definition for the neighbor table
 - API definition for the forwarding table
 - possible join for neighbor and forwarding table
 - hooks for various routing protocols
 - ???

## Discussion summary February 5th
 - routing and neighbor discovery:
   - general steps for forwarding:
     - look into FIB, get PID for link layer + next hop address
     - translate next hop address to link layer address via NIB
     - send to link layer with given FIB
   - for proactive routing fine, but reactive does not work
     - solution: FIB knows that protocol is reactive, returns
       PID to routing event loop + next hop address == NULL if no address was found</br>
       ⇒ network layer does not lookup NIB, but sends immediately to routing event loop which is now responsible for packet

## Discussion summary February 6th
 - demultiplexing of options/subtypes on example IPv6:
   - packet received: not for me:
     - check for extension headers to find possible source routing extension
     - if found: send to next hop and remove it from source routing extension
     - look into FIB (see February 5th)
   - packet received: for me:
     - look into next header field:
       - give to next protocol if corresponding demux context is registered
     - if extension header: Do the thing
     - if ICMPv6: give to ICMPv6 module
     - ICMPv6 demultiplexes packet:
       - give to next protocol if corresponding demux context is registered
       - if error: handle it
       - if echo: handle it
       - if ndp: give to ndp …… and so on
       - if rpl: give to rpl thread
 - setting header + options: just implement functions for this.
 - packets are set network + transport header on socket/application layer
 