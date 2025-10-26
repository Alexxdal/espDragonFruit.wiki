# SPI Protocol
SPI protocol works sending a fixed proto_frame_t with same size on master and slaves, communication is async full-duplex, this means that when master send a request, slave send response on the next master request if the slave is ready, master have a polling task that send a polling message every ~150 milliseconds and the slave respond with his internal structure boast_status_t with all the status information.

### Table with commands associated with slave response

| MASTER              | SLAVE                          |
| ------------------- | ------------------------------ |
| CMD_BOARD_STATUS    | CMD_BOARD_STATUS_RESPONSE      |
| CMD_BOARD_INFO      | CMD_BOARD_INFO_RESPONSE        |
| CMD_WIFI_CONFIG     | CMD_WIFI_CONFIG_RESPONSE       |
| CMD_WIFI_CHANNEL    | CMD_WIFI_CHANNEL_RESPONSE      |
| CMD_WIFI_SCAN       | CMD_WIFI_SCAN_RESPONSE         |
| ------------------- | CMD_WIFI_SCAN_RESULTS_RESPONSE |
