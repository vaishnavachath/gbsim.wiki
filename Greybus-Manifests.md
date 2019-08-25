The manifest is a data structure containing the manifest header along with a set of descriptors. The manifest allows the Application Processor to learn about the capabilities of the interface and creates devices within the kernel to represent the interface.

A minimal manifest file contains the manifest-header , interface-descriptor,string-descriptors,bundle-descriptor, function-descriptors(I2C,SPI,UART,GPIO,..) and c-port descriptors.An Example manifest for a simple SPI device is shown below : 
```
;
; Simple SPI Interface Manifest
;
; Copyright 2015 Google Inc.
; Copyright 2015 Linaro Ltd.
;
; Provided under the three clause BSD license found in the LICENSE file.
;

[manifest-header]
version-major = 0
version-minor = 1

[interface-descriptor]
vendor-string-id = 1
product-string-id = 2

; Interface vendor string (id can't be 0)
[string-descriptor 1]
string = Vendor Name
; Driver Name string (id can't be 0)
[string-descriptor 2]
string = Device Name

; - Control cport's id must be 0 and its bundle number must be 0.
; - No other bundle or control cport may use these values.
; - Class and protocol of bundle and cport must be marked as 0x00.
;
;Control protocol on CPort 0
[cport-descriptor 0]
bundle = 0
protocol = 0x00

;Control protocol Bundle 0
[bundle-descriptor 0]
class = 0

; SPI protocol on CPort 1
[cport-descriptor 1]
bundle = 1
protocol = 0x0b

; Bundle 1
[bundle-descriptor 1]
class = 0x0a
```
### Manifest Header Properties

This section contains the version of the Manifest file : ```version-major``` & ```version-minor```

### Interface Descriptor Properties

This section contains the Vendor and Product String definitions : ```vendor-string-id``` , ```product-string-id``` and ```string descriptors```

### CPORT Descriptors

* ``` cports ``` - They are a lot like sockets and are called "connection ports" (or CPorts).The first CPort within the interface is always the control CPort (CPort0, which is not part of any bundle) while the rest of the CPorts are numbered starting with one. CPort0 is special and is used for the management of its interface,the AP starts enumerating its interfaces over CPort0.Each CPort is managed by exactly one protocol.

* ``` Greybus Protocols ``` - The Greybus protocols define the layout and semantics of messages that are exchanged over a Greybus connection. Each Greybus protocol defines a set of operations, with formats of their request and response messages. It also defines which side of the connection can initiate each request. 

### Greybus Protocols
| Protocol| Value | 
| -------------  | -------------  | 
| CONTROL  | 0x00  |
| GPIO | 0x02 | 
| I2C  | 0x03  |
| UART| 0x04 | 
| HID  | 0x05  |
| USB | 0x06 | 
| SDIO  | 0x07  |
| POWER_SUPPLY| 0x08 | 
| PWM  | 0x09  |
| SPI | 0x0b |
| DISPLAY | 0x0c |

### Greybus Classes
| Class | Value | 
| -------------  | -------------  | 
| CONTROL | 0x00  |
| HID | 0x05 | 
| POWER_SUPPLY | 0x05 | 
| **BRIDGED_PHY** | **0x0a** | 
| DISPLAY | 0x0c | 