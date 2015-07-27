UCX code consists of 3 parts:
* Protocol Layer - *UCP*
* Transport Layer - *UCT*
* Services - *UCS*

![d1](oucx_diag1.jpg)

## Protocol Layer

Supports all functionality described in the API, and does not require knowledge of particular hardware. It would try to provide best "out-of-box" performance, combining different hardware mechanisms and transports. It may emulate features which are not directly supported in hardware, such as one-sided operations. In addition, it would support common software protocols which are not implemented in hardware, such as tag matching and generic active messages.
More details [[here|UCP Design]]

## Transport Layer

Provides direct access to hardware capabilities, without decision logic which would prefer one hardware mechanism over another. Some functionality may not be supported, due to hardware limitations. The capabilities are exposed in the interface.  
More details [[here|UCT Design]].

## Services

Collection of generic services, data structures, debug aids, etc. 


## Responsibilities of each layer

<table>
  <tr>
    <td>What</td>
    <td>Where</td>
    <td>Why</td>
  </tr>
  <tr>
    <td>Tag matching</td>
    <td>High level</td>
    <td>Software protocol</td>
  </tr>
  <tr>
    <td>RMA/AMO emulation</td>
    <td>High level</td>
    <td>Software protocol</td>
  </tr>
  <tr>
    <td>Fragmentation</td>
    <td>High level</td>
    <td>Software protocol</td>
  </tr>
  <tr>
    <td>Pending queue</td>
    <td>High level</td>
    <td>Stateful</td>
  </tr>
  <tr>
    <td>Multi-transport/channel/rail</td>
    <td>High level</td>
    <td>OOB optimization</td>
  </tr>
  <tr>
    <td>Select inline/bcopy/zcopy</td>
    <td>High level</td>
    <td>optimization logic</td>
  </tr>
  <tr>
    <td>Reliability (e.g UD)</td>
    <td>Low level</td>
    <td>Transport specific</td>
  </tr>
  <tr>
    <td>DMA buffer ownership</td>
    <td>Low level</td>
    <td>Transport specific</td>
  </tr>
  <tr>
    <td>Memory registration cache</td>
    <td>Low level</td>
    <td>Transport dependent</td>
  </tr>
</table>


See also: 
* [[Send side progress completion]]
* [[Design discussion]]