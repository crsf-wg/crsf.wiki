Telemetry Item / CRSFv3

Uplink (TX to RX) signal information

* uint8_t RSSI dBm (positiveized?)
* uint8_t RSSI percent (0-100)
* uint8_t Link Quality (0-100) 0 indicates disconnected
* int8_t SNR
* uint8_t downlink (sic) power - not currently populated
* uint8_t Packet rate FPS / 10 - not currently populated. CapnBry: there is no spec for this so I'm going to call it FPS/10
  * e.g. 50Hz sent as 0x05 / 5
  * e.g. 150Hz sent as 0x0F / 15
  * e.g. 333Hz sent as 0x21 / 33
  * e.g. 1000Hz sent as 0x64 / 100