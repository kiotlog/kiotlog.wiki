# MQTT Bridge

## Data from The Things Network
In order to get data from your TTN application configure an MQTT bridge from TTN to Kiotlog's platform internal MQTT broker (Emqtt).

You can do this writing a simple MQTT client o just configuring a [mosquitto](http://mosquitto.org/) instance to behave as a MQTT bridge. Take a look at Kiotlog's [Dockerfiles](https://github.com/kiotlog/dockerfiles) to get an [example configuration file](https://github.com/kiotlog/dockerfiles/blob/master/mosquitto/mosquitto.conf).

### Example (from Kiotlog's microservices):
This configuration will forward any message from TTN's `+/devices/+/up` topic to Kiotlog's `/lorawan/+/devices/+/up` topic. 

    port 9883

    connection ttn
    address eu.thethings.network
    remote_username <Name of your TTN application>
    remote_password <Access Key for your TTN application>
    topic +/devices/+/up in 0 /lorawan/

    connection emqtt
    address emqtt
    topic # out

## Data from other MQTT clients

Kiotlog platform exposes an MQTT broker to port `1883` (take a look to [EMQTT Compose configuration](https://github.com/kiotlog/dockerfiles/blob/master/docker-compose.yml#L30) for other MQTT-related services/ports exposed).

Configure your MQTT client to connect to `<IP address of your Kiotlog instance>:1883` and send payload to topic `/lorawan/<my-app-id>/devices/<my-dev-id>/up` using the same `JSON` schema specified by The Things Network [Uplink Messages](https://www.thethingsnetwork.org/docs/applications/mqtt/api.html#uplink-messages) documentation.

### Minimal payload example

    {
        "app_id": "my-app-id",              // Will default to my-app-id in topic if missing
        "dev_id": "my-dev-id",              // Will default to my-app-id in topic if missing
        "payload_raw": "AQIDBA==",          // Base64 encoded payload: [0x01, 0x02, 0x03, 0x04]
        "metadata": {
            "time": "1970-01-01T00:00:00Z",   // Time when the server received the message
            "gateways": [
            {
                "gtw_id": "ttn-herengracht-ams", // EUI of the gateway
                "timestamp": 12345,              // Timestamp when the gateway received the message
                "time": "1970-01-01T00:00:00Z",  // Time when the gateway received the message - left out when gateway does not have synchronized time
                "channel": 0,                    // Channel where the gateway received the message
                "rssi": -25,                     // Signal strength of the received message
                "snr": 5,                        // Signal to noise ratio of the received message
                "rf_chain": 0,                   // RF chain where the gateway received the message
                "latitude": 52.1234,             // Latitude of the gateway reported in its status updates
                "longitude": 6.1234,             // Longitude of the gateway
                "altitude": 6                    // Altitude of the gateway
            }
            ]
        }
    }

## Data from other MQTT brokers

Same as per data from TTN, configure a `mosquitto` instance to act as an MQTT bridge.
