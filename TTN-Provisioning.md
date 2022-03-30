Although The Things Network (TTN) supports LoRaWAN 1.1, the implementation in TTN network server v.3.18.2 is [not compatible](LoRaWAN-1.1-Compatibility) with the firmware.  For the time being, you may need to configure your device as LoRaWAN 1.0.4.

When adding our device through TTN Console, select "LoRaWAN Specification 1.0.4" as your LoRaWAN version and "RP002 Regional Parameters 1.0.1" as your Regional Parameters version. Set both AppKey and NwkKey to the key configured using the AT command `AT+APPKEY`.

You can also use [`ttn-lw-cli`](https://www.thethingsindustries.com/docs/getting-started/cli/installing-cli/) to provision your device from the command line. Here is how you can provision your device for OTAA:
```txt
ttn-lw-cli end-devices create <your-app-id> <your-device-name> \
    --lorawan-version MAC_V1_0_4                               \
    --join-eui 0101010101010101                                \
    --dev-eui <DevEUI>                                         \
    --root-keys.app-key.key <AppKey>                           \
    --root-keys.nwk-key.key <AppKey>                           \
    --frequency-plan-id US_902_928_FSB_2                       \
    --lorawan-phy-version RP002_V1_0_1
```

To generate a new random AppKey you can use:
```sh
AppKey=$(openssl enc -aes-128-cbc -k secret -P -md sha1 2>/dev/null | grep ^key= | cut -d = -f 2)
```