The modem provides an AT command interface on the Type ABZ module's low-power UART port (pins 23 and 24). By default and upon a factory reset, the port is configured as 19200 8-N-1 (8 data bits, no parity, 1 stop bit).

All commands start with the case-sensitive prefix `AT` and are terminated with a carriage return (ASCII 0x0D). The following rules in the augmented Backus-Naur form (ABNF) \[[RFC 5234](https://datatracker.ietf.org/doc/html/rfc5234), [RFC 7405](https://datatracker.ietf.org/doc/html/rfc7405)\] describe the general syntax of all AT commands:
```abnf
command = %s"AT" name (get / set / async) ; the prefix AT is case-sensitive
name    = ("+" / "$") id                  ; AT command names are case-sensitive
id      = 1*(VCHAR)                       ; VCHAR can expand to any visible character except "?" and "="
get     = "?" CR
set     = "=" 1*OCTET CR                  ; OCTET can expand to any character except CR
async   = [params] CR [data]              ; The length of data must be determined by params
params  = SP param *("," param)           ; A list of parameters delimited by ","
param   = 1*OCTET                         ; OCTET can expand to any character except "," and CR
data    = 1*OCTET                         ; The number of octets is determined by one of the parameters
```
The modem acknowledges all AT commands with a response. The following rules describe the general syntax of the response:
```abnf
response = "+" (success / failure) CRLF CRLF
success  = %s"OK" ["=" value]
failure  = %s"ERR" = code
value    = 1*OCTET                        ; OCTET can expand to anything except CR and LF
code     = "-" number
number   = 1*DIGIT
```
An `+OK` response indicates that the command was understood and has been accepted for processing. An `+ERR` response indicates that the modem could not process the command. The code can be any of the following values:
| Code | Meaning                                        |
|------|------------------------------------------------|
| -1   | Unknown command                                |
| -2   | Invalid number of parameters                   |
| -3   | Invalid parameter value(s)                     |
| -4   | Factory reset failed                           |
| -5   | Device has not joined LoRaWAN yet              |
| -6   | Device has already joined LoRaWAN              |
| -7   | Resource unavailable: LoRa MAC is transmitting |
| -8   | New firmware version must be different         |
| -9   | Missing firmware information                   |
| -10  | Flash read/write error                         |
| -11  | Firmware update failed                         |
| -12  | Payload is too long                            |
| -13  | Only supported in ABP activation mode          |
| -14  | Only supported in OTAA activation mode         |
| -15  | RF band is not supported                       |
| -16  | Power value too high                           |
| -17  | Not supported in the current band              |
| -18  | Cannot transmit due to duty cycling            |
| -19  | Channel unavailable due to LBT or error        |
| -20  | Too many link check requests                   |

The modem also generates asynchronous notifications in response to network activity or internal state changes. The following rules describe the general syntax of asynchronous notifications:
```abnf
notification = "+" (recv / event / ack / answer)
recv         = %s"RECV" "=" number "," number CRLF CRLF [data] ; See above for number and data
event        = %s"EVENT" "=" number "," number CRLF CRLF       ; See above for number
ack          = (%s"ACK" / %s"NOACK") CRLF CRLF
answer       = %s"ANS" "=" number [params] CRLF CRLF           ; See above for number and params
```
| Event      | Meaning                       |
|------------|-------------------------------|
| +EVENT=0,0 | Modem rebooted                |
| +EVENT=0,1 | Factory reset                 |
| +EVENT=0,2 | Modem switched to bootloader  |
| +EVENT=0,3 | Modem halted                  |
| +EVENT=1,0 | Join failed                   |
| +EVENT=1,1 | Join succeeded                |
| +EVENT=2,0 | Server did not respond        |
| +EVENT=2,1 | Received response from server |
| +EVENT=2,2 | Uplink retransmitted          |

The modem implements three types of AT commands: **getters**, **setters**, and **asynchronous**. A single AT command can support all three types simultaneously, or just a subset of the types.

**Getter** AT commands are terminated with `?`, for example, `AT+UART?`. Most getter commands returns a value immediately in the `+OK` response, for example, `+OK=19200,8,1,0,0`. The syntax of the value is command-specific. A small number of getters return a longer value on separate lines between the command and an `+OK` response which terminates the output, for example:
```txt
AT$CHANNELS?
$CHANNELS: 0,902300000,0,0,3,0
...
$CHANNELS: 0,909100000,0,0,3,0
+OK
``` 

**Setter** AT commands are of the form `AT<name>=<value>`, for example, `AT+UART=9600`. The syntax of the value is command-specific. Setter commands return no value via the `+OK` response. Setters are generally used to modify modem parameters. Since a setter must report the status of the operation immediately, they cannot be used to perform operations that require network communication.

**Asynchronous** AT commands are of the form `AT<name> [params]`, for example, `AT+LNCHECK`. An asynchronous command can accept a variable number of comma-delimited parameters separated from the command by a single space (ASCII 0x20). Some asynchronous commands also accept arbitrary data (payload) following the CR character that terminates the command. Asynchronous commands are generally used to perform operations that do not complete immediately, e.g., uplink transmission, factory reset, reboot, etc. The modem acknowledges the reception of an asynchronous command with `+OK`. This response only indicates that the modem enqueued the command for processing. The status of the operation will be reported via separate event notifications, for example, `+EVENT=2,1`.  

Two meta commands can be used to display a list of all AT commands implemented in the modem: `AT$HELP` and `AT+CLAC`. The first returns a list of all implemented AT commands followed by a short description of each. The second returns AT command names only. _Note that the output of `AT$HELP` and `AT+CLAC` is not terminated with `+OK`. That's an exception; these commands are meant to be used interactively from the terminal by the user._

The modem implements two sets of AT commands. The commands that start with the prefix `AT+` are designed to be compatible with the AT commands implemented by the Murata Modem firmware in the [Type ABZ-93](https://www.murata.com/en-us/products/connectivitymodule/lpwa/overview/lineup/type-abz-093) line of modules. The commands that start with the prefix `AT$` are custom extension AT commands designed specifically for this firmware. The extension commands generally provide additional functionality not found in the `AT+` set.

The rest of this page documents individual AT commands.

# AT+UART

Configure the baud rate of the AT interface UART port. This command can only be used to configure the baud rate of the port. Other parameters such as data bits, parity, or stop bits cannot be configured. Only the following baud rate values are supported: 4800, 9600, 19200, 38400. The configured value is permanently stored in NVM (EEPROM). _The modem will switch to the newly configured baud rate after reboot._

```txt
AT+UART?
+OK=19200,8,1,0,0

AT+UART=9600
+OK
```
**See also**: [`AT+REBOOT`](#atreboot)

# AT+VER

Return the version string and build date of the modem's firmware. This command returns a version string compatible with the Murata Modem firmware. The version is hard-coded to 1.1.06 for compatibility reasons. The syntax of the build date component is also designed to be compatible with the Murata Modem firmware.
```txt
AT+VER?
+OK=1.1.06,Mar 31 2022 12:35:07
```

**See also**: [`AT$VER`](#atver-1)

# AT+DEV

Return the model of the Type ABZ module hardware. This command always returns the string "ABZ".
```txt
AT+DEV?
+OK=ABZ
```

# AT+REBOOT

Restart the modem. The command returns `+OK` immediately. Upon successful reboot, the modem sends an asynchronous notification: `+EVENT=0,0`.
```txt
AT+REBOOT
+OK

+EVENT=0,0
```

# AT+FACNEW

Re-initialize all modem parameters to factory defaults. Upon restoring all parameters, the modem automatically performs a reboot. A successful reset to factory defaults is signaled with `+EVENT=0,1`. A successful reboot is indicated with `+EVENT=0,0`.

```txt
AT+FACNEW
+OK

+EVENT=0,1

+EVENT=0,0
```
**See also**: [`AT+REBOOT`](#atreboot)

# AT+BAND

Configure the region to be used by the modem. When used as a getter, the command returns the id (number) of the currently activated region. The following table summarizes the regions supported by the firmware. _Note: The transceiver in the Type ABZ module only supports 868 MHz and 915 MHz frequency bands. Thus, the module will not be able to transmit in, e.g., EU433 even though you could select the region in the firmware._
| ID    | 0     | 1     | 2     | 3     | 4     | 5     | 6     | 7     | 8     | 9     |
|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| Region| AS923 | AU915 | CN470 | CN779 | EU433 | EU868 | KR920 | IN865 | US915 | RU864 |

When you select the same region as the currently active region, the modem will only respond with `+OK`. When you select a different region, the modem will perform a partial factory reset indicated by `+EVENT=0,1`, followed by a reboot indicated by `+EVENT=0,0`. A partial factory reset configures factory defaults for all LoRaWAN-related parameters, but leaves system parameters such as the UART port baud rate unmodified.

```txt
AT+BAND?
+OK=8

AT+BAND=5
+OK

+EVENT=0,1

+EVENT=0,0
```

# AT+CLASS

Configure the LoRaWAN device class. The device class determines how the LoRa receiver operates. In class A the LoRa receiver is only active during two short time windows that follow the transmission of an uplink. In class C the receiver is active at all times and can receive downlink messages at any time. Keeping the receiver permanently activated will increase the power consumption of the device considerably. Thus, class C mode is only suitable for mains-powered devices.

The following table summarizes the supported classes and their IDs.
| ID    | 0 | 1 | 2 |
|-------|---|---|---|
| Class | A | B | C |

**Please note that this AT command can only be used to switch between classes A and C. Switching to class B is not supported.**

The LoRaWAN class of the device can only be switched while the device is idle, i.e., when the device has no uplink or downlink operation in progress.

```txt
AT+CLASS?
+OK=0

AT+CLASS=2
+OK
```

# AT+MODE

Configure or query the LoRaWAN network activation mode to be used by the device. The value 1 switches the modem into the over the air activation (OTAA) mode. The value 0 switches the modem into the activation by provisioning (ABP) mode. The default mode is ABP.

```txt
AT+MODE?
+OK=0

AT+MODE=1
+OK
```

# AT+DEVADDR

Get or set the LoRaWAN device address (DevAddr) assigned to the modem. In OTAA mode, the device address is generally assigned by the network server upon Join. In ABP mode, the device address must be manually configured using this command.

Upon factory reset, the modem generates a random DevAddr.

The DevAddr is a 32-bit value. In the AT command interface it is encoded in a hexadecimal format with the most significant byte (MSB) transmitted first.

```txt
AT+DEVADDR?
+OK=00C86190

AT+DEVADDR=00123456
+OK
```

# AT+DEVEUI

Configure the LoRaWAN device EUI (DevEUI). The DevEUI is a 64-bit globally unique extended identifier assigned to the device by the manufacturer. Upon factory reset, the device is assigned a DevEUI derived from the unique identifier of the microcontroller. The AT command interface transmits the DevEUI encoded in a hexadecimal format.

*Note: In the original Type ABZ firmware factory reset does not change the DevEUI. Our implementation restores the DevEUI to the value derived from the unique MCU identifier.*

```txt
AT+DEVEUI?
+OK=3632313961398608

AT+DEVEUI=3632313961398608
+OK
```

# AT+APPEUI

Query or set the LoRaWAN AppEUI. In recent LoRaWAN specifications, the parameter was renamed to JoinEUI. The AppEUI is a 64-bit globally unique identifier that identifiers the join server (or the application server). This value is meant to identify the server that shares the device's root application (AppKey) and network (NwkKey) keys. In the AT command interface the AppEUI/JoinEUI is encoded in a hexadecimal format.

The default value is 0101010101010101.

```txt
AT+DEVEUI?
+OK=0101010101010101

AT+DEVEUI=0202020202020202
+OK
```
**See also**: [`AT$JOINEUI`](#atjoineui), [`AT+APPKEY`](#atappkey), [`AT$NWKKEY`](#atnwkkey)

# AT+NWKSKEY

Get or set the LoRaWAN network session key (NwkSKey). The network session key is a 128-bit symmetric key that secures communication between the device and the network server. In OTAA mode, the key is automatically negotiated between the device and the network server during Join. Thus, there is no need for the application to use this command. In ABP mode, a unique key must be provided by the application during provisioning. 

You can generate a new random NwkSKey with OpenSSL as follows:
```sh
openssl enc -aes-128-cbc -k secret -P -md sha1 2>/dev/null | grep ^key= | cut -d = -f 2
```

This AT command is designed for LoRaWAN 1.0 activation. Since the underlying implementation is LoRaWAN 1.1 compatible, this command configures the following keys with the same value: FNwkSIntKey, SNwkSIntKey, NwkSEncKey. If you wish to configure these keys individually, use `AT$FNWKSINTKEY`, `AT$SNWKSINTKEY`, or `AT$NWKSENCKEY` instead.

When used to obtain the currently configured value, the command returns the value of FNwkSIntKey.

In the AT command interface the key is encoded in a hexadecimal format. The default value after factory reset is 2B7E151628AED2A6ABF7158809CF4F3C.

```txt
AT+NWKSKEY?
+OK=0EBE7178CC09F92B6F66C641AC8E89EF

AT+NWKSKEY=0EBE7178CC09F92B6F66C641AC8E89EF
+OK
```
**See also**: [`AT$FNWKSINTKEY`](#atfnwksintkey), [`AT$SNWKSINTKEY`](#atsnwksintkey), [`AT$NWKSENCKEY`](#atnwksenckey)

# AT+APPSKEY

Get or set the LoRaWAN application session key (AppSKey). The application session key is a 128-bit symmetric key that secures communication between the device and the application server. In OTAA mode, the key automatically negotiated between the device and the network during Join. Thus, there is no need for the application to use this command. In ABP mode, a unique key must be provided by the application during provisioning.

You can generate a new random NwkSKey with OpenSSL as follows:
```sh
openssl enc -aes-128-cbc -k secret -P -md sha1 2>/dev/null | grep ^key= | cut -d = -f 2
```

In the AT command interface the key is encoded in a hexadecimal format. The default value after factory reset is 2B7E151628AED2A6ABF7158809CF4F3C.

```txt
AT+APPSSKEY?
+OK=0EBE7178CC09F92B6F66C641AC8E89EF

AT+APPSSKEY=0EBE7178CC09F92B6F66C641AC8E89EF
+OK
```

# AT+APPKEY

Get or set the LoRaWAN root application key (AppKey). The AppKey is a 128-bit symmetric key that is used to derive an application session key (AppSKey) during LoRaWAN OTAA Join.

This AT command is designed for LoRaWAN 1.0 activation. LoRaWAN 1.1 introduced an additional root key called NwkKey. Since the underlying implementation is LoRaWAN 1.1 compatible, this command configures both AppKey and NwkKey with the same value. If you wish to configure the two keys individually, use `AT$APPKEY` or `AT$NWKKEY` instead.

You can generate a new random NwkSKey with OpenSSL as follows:
```sh
openssl enc -aes-128-cbc -k secret -P -md sha1 2>/dev/null | grep ^key= | cut -d = -f 2
```

When used to obtain the currently configured value, the command returns the value of AppKey.

```txt
AT+APPKEY?
+OK=2B7E151628AED2A6ABF7158809CF4F3C

AT+APPKEY=2B7E151628AED2A6ABF7158809CF4F3C
+OK
```

**See also**: [`AT$APPKEY`](#atappkey-1), [`AT$NWKKEY`](#atnwkkey)

# AT+JOIN

# ~~AT+JOINDC~~
Not yet implemented.

# AT+LNCHECK

# ~~AT+RFPARAM~~
Not yet implemented.

# AT+RFPOWER

# AT+NWK

# AT+ADR

# AT+DR

# AT+DELAY

# ~~AT+ADRACK~~

# AT+RX2

# AT+DUTYCYCLE

# AT+SLEEP

# AT+PORT

# AT+REP

# AT+DFORMAT

# AT+TO

# AT+UTX

# AT+CTX

# ~~AT+MCAST~~

# AT+PUTX

# AT+PCTX

# AT+FRMCNT

# AT+MSIZE

# AT+RFQ

# AT+DWELL

# AT+MAXEIRP

# ~~AT+RSSITH~~

# ~~AT+CST~~

# ~~AT+BACKOFF~~

# AT+CHMASK

# AT+RTYNUM

# AT+NETID

# AT$CHANNELS

# AT$VER

# AT$DBG

# AT$HALT

# AT$JOINEUI

# AT$NWKKEY

# AT$APPKEY

# AT$FNWKSINTKEY

# AT$SNWKSINTKEY

# AT$NWKSENCKEY

# AT$CHMASK

# AT$RX2

# AT$DR

# AT$RFPOWER

# AT$LOGLEVEL

Configure the amount of logging information output by the firmware to the USART interface. The following table summarizes allowed values and how they are mapped to log levels:
| Value | 0    | 1     | 2    | 3       | 4     | 5   |
|-------|------|-------|------|---------|-------|-----|
| Level | DUMP | DEBUG | INFO | WARNING | ERROR | OFF |

Use 0 to output the maximum amount of logging information. Use 5 to disable logging altogether.

The default value depends on the firmware compilation mode. When compiled in DEBUG mode, the default value is 0. When compiled in RELEASE mode, the default value is 5.

_Note: This setting is not saved in NVM (EEPROM). It will revert to the default value upon reboot._

```txt
AT$LOGLEVEL?
+OK=0

AT$LOGLEVEL=2
+OK
```
