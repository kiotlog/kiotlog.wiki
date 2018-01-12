# Add HTTP Basic Authentication tokens to devices definition.

TODO

# Receive Data from SigFox

## Adding Custom Callback for Kiotlog HTTP Receiver <a name="sigfoxsetup"></a>

1. Create a new Custom Callback and set following parameters:

    - _Type_: _Data_ - _Uplink_
    - _Channel_: _URL_

2. Leave _Custom Paylod Config_ empty and set _Url pattern_ to

    `http://<Server URL>/sigfox/<devicetype id>/devices/{device}/up`

    replacing `<Server URL>` with the URL of your Kiotlog instance hostname or public IP Address and `<devicetype id>`
with the *id* of your callback Device Type (you can retrieve it from _Information_ tab of _Device Type_ page).

3. Set _Use HTTP Method_ to _POST_.
4. Add Authentication Headers

TODO

5. Set _Content type_ to `application/json` and fill _Body_ with following JSON object:

        {
            "app_id": "<devicetype id>",
            "dev_id": "{device}",
            "counter": {seqNumber},
            "is_retry": {duplicate},
            "payload_raw": "{data}",
            "payload_fields": {},
            "metadata": {
                "time": {time},
                "rssi": {rssi},
                "snr": {snr},
                "avg_snr": {avgSnr},
                "station": "{station}",
                "latitude": {lat},
                "longitude": {lng}
            }
        }

    replacing `<devicetype id>` with the *id* of your callback Device Type (see above). Please, see [Minimal MANDATORY Body](#minimalbody) for alternative **minimal** bodies. 

##  Minimal MANDATORY Body <a name="minimalbody"></a>

- With Timestamp from Database INSERT time.

        {
            "payload_raw": "{data}",
        }

- With Timestamp from SigFox BaseStation

        {
            "payload_raw": "{data}",
            "metadata": {
                "time": {time}
            }
        }

# Receive Data from a generic HTTP client

Configure your HTTP client to `POST` a request to URL `http://<Server URL>/sigfox/<devicetype id>/devices/{device}/up` with `Content Type: application/json` and authentication headers and `JSON` body as per previous SigFox Callback istructions.
