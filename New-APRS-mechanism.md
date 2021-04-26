This mechanism is quite clever, and can use both Analog/AX25 APRS, as well as APRS over DMR.

There are a few settings in different sections which need to be set to make it work. There are a few settings I haven't fully reverse engineered either.

## Under DMR Service:

        "GPS On/off": "On",
        "GPS Interval": 0, (disables 'OLD' mechanism')
        "GPS Channel group ID": 9, (Irrelevant, part of old mechanism)
        "GPS Channel channel ID": 2 (Irrelevant, part of old mechanism)
    },


## Under the APRS section:

"APRS": {
        "Manual TX interval": 0,