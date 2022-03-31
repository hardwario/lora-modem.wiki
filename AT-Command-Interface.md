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
An `+OK` response indicates that the command was understood and has been accepted for processing. An `+ERR` response indicates that the modem could not process the command. 

The modem also generates asynchronous notifications in response to network activity or internal state changes. The following rules describe the general syntax of asynchronous notifications:
```abnf
notification = "+" (recv / event / ack / answer)
recv         = %s"RECV" "=" number "," number CRLF CRLF [data] ; See above for number and data
event        = %s"EVENT" "=" number "," number CRLF CRLF       ; See above for number
ack          = (%s"ACK" / %s"NOACK") CRLF CRLF
answer       = %s"ANS" "=" number [params] CRLF CRLF           ; See above for number and params
```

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

The following AT commands have been implemented:
| Command      | Status |
|--------------|--------|
| AT+UART      | done   |
| AT+VER       | done   |
| AT+DEV       | done   |
| AT+REBOOT    | done   |
| AT+FACNEW    | done   |
| AT+BAND      | done   |
| AT+CLASS     | done   |
| AT+MODE      | done   |
| AT+DEVADDR   | done   |
| AT+DEVEUI    | done   |
| AT+APPEUI    | done   |
| AT+NWKSKEY   | done   |
| AT+APPSKEY   | done   |
| AT+APPKEY    | done   |
| AT+JOIN      | done   |
| AT+JOINDC    |        |
| AT+LNCHECK   | done   |
| AT+RFPARAM   |        |
| AT+RFPOWER   | done   |
| AT+NWK       | done   |
| AT+ADR       | done   |
| AT+DR        | done   |
| AT+DELAY     | done   |
| AT+ADRACK    |        |
| AT+RX2       | done   |
| AT+DUTYCYCLE | done   |
| AT+SLEEP     | done   |
| AT+PORT      | done   |
| AT+REP       | done   |
| AT+DFORMAT   | done   |
| AT+TO        | done   |
| AT+UTX       | done   |
| AT+CTX       | done   |
| AT+MCAST     |        |
| AT+PUTX      | done   |
| AT+PCTX      | done   |
| AT+FRMCNT    | done   |
| AT+MSIZE     | done   |
| AT+RFQ       | done   |
| AT+DWELL     | done   |
| AT+MAXEIRP   | done   |
| AT+RSSITH    |        |
| AT+CST       |        |
| AT+BACKOFF   |        |
| AT+CHMASK    | done   |
| AT+RTYNUM    | done   |
| AT+NETID     | done   |