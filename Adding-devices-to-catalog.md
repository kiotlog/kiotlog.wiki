# Adding new device

Add new entries to `devices` table providing at least following columns:

- `device`: Device ID from IoT backend (SigFox or others). **MUST** be unique.
- `meta`: JSON object with information metadata, eg:

        {
            "name": "18B8D6"
            "description": "MKRFOX1200 Roaming"
        }

- `frame`: JSON object with frame setup, eg:

        {
            "bigendian": false,
            "bitfields": false
        }
    
    indicating that device will send data as **packed struct** (set to ` "bitfields": "true"` for **bitfields struct**) in **little endian** order. YMMV. **Default** field is auto-generated with **packed struct** in **big endian** (network) order.
    
    Please, note that unique `id` (UUIDv4) will be auto-generated.
        
# Adding sensors for devices

Add new sensors with `device_id` foreign key set to device `id` generated at previous step. For each sensor provide at least (**MANDATORY**) `meta` and `fmt` fields:

- `meta`: eg. `{"name": "Terrain Temperature"}`
- `conversion_id`: select relevant conversion function from `conversions` table.
- `sensor_type_id`: select sensor type from `sensors_types` table (required by conversion functions for max/min values).

## Packed Struct Data

- `fmt`: eg. `{"index": 0, "fmt_chr": "h"}` where `index` is the index of sensor's measure
       field inside packed struct and `fmt_chr` is format character as in Python's
       [struct.pack](https://docs.python.org/3/library/struct.html#struct.pack) method
       ([Format Strings](https://docs.python.org/3/library/struct.html#struct-format-strings)).

   **Example**: With C/C++ struct defined as:

        typedef struct __attribute__ ((packed)) sigfox_message {
            uint8_t status;
            int16_t dhtTemperature;
            uint16_t dhtHumidity;
            int16_t moduleTemperature;
            uint8_t lastMessageStatus;
        } SigfoxMessage;


   create five new `sensors` entries with following `meta` and `fmt` (`id` will be auto-generated).


| id | meta | fmt |
| ---|------|---- |
| 43df5a85-d579-4de2-aac8-399258488cab|{"name": "status"}|{"index": 0, "fmt_chr": "B"}|
| 8991ba0d-6263-4a98-ba39-b39b527ba09a|{"name": "temperature"}|{"index": 1, "fmt_chr": "h"} |
| acceb97a-abf7-458e-96ac-800ec3c2722c|{"name": "humidity"}|{"index": 2, "fmt_chr": "H"} |
| cb710293-fa09-4fc6-8e16-db8b8ad5ff2c|{"name": "temperature_interal"}|{"index": 3, "fmt_chr": "h"} |
| c319187d-4d91-4d67-b6e6-f83f13e774c0|{"name": "last"}|{"index": 4, "fmt_chr": "B"} |

## Bitfields Struct Data
- `fmt`: **TODO**