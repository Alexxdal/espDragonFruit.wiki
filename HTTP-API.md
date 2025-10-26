# HTTP API
Master board use an http server for UI, this is a list of API call:

## GET /status
Returns a JSON string with information and status for master and slaves
```
{
  "master": {
    "chip": {
      "model": 9,
      "cores": 2,
      "revision": 2,
      "features": 18
    },
    "ram": {
      "total_internal": 375291,
      "free_internal": 180971,
      "largest_contig": 110592,
      "spiram_size": 8367528
    },
    "modules": {
      "spi": true,
      "netif": true,
      "wifi_init": true,
      "wifi_started": true,
      "bluetooth": false
    },
    "wifi": {
      "ap_ssid": "espDragonFruit",
      "ap_password": "espDragonFruit",
      "ap_channel": 1,
      "mode": 3
    }
  },
  "slave1": {
    "chip": {
      "model": 1,
      "cores": 2,
      "revision": 101,
      "features": 50
    },
    "ram": {
      "total_internal": 321276,
      "free_internal": 188664,
      "largest_contig": 110592,
      "spiram_size": 0
    },
    "modules": {
      "spi": true,
      "netif": true,
      "wifi_init": true,
      "wifi_started": true,
      "bluetooth": false
    },
    "wifi": {
      "ap_ssid": "",
      "ap_password": "",
      "ap_channel": 0,
      "mode": 1
    }
  },
  "slave2": {
    "chip": {
      "model": 23,
      "cores": 1,
      "revision": 100,
      "features": 82
    },
    "ram": {
      "total_internal": 321599,
      "free_internal": 160791,
      "largest_contig": 155648,
      "spiram_size": 4174384
    },
    "modules": {
      "spi": true,
      "netif": true,
      "wifi_init": true,
      "wifi_started": true,
      "bluetooth": false
    },
    "wifi": {
      "ap_ssid": "",
      "ap_password": "",
      "ap_channel": 0,
      "mode": 1
    }
  },
  "slave3": {
    "chip": {
      "model": 9,
      "cores": 2,
      "revision": 2,
      "features": 18
    },
    "ram": {
      "total_internal": 380171,
      "free_internal": 213991,
      "largest_contig": 188416,
      "spiram_size": 8374040
    },
    "modules": {
      "spi": true,
      "netif": true,
      "wifi_init": true,
      "wifi_started": true,
      "bluetooth": false
    },
    "wifi": {
      "ap_ssid": "",
      "ap_password": "",
      "ap_channel": 0,
      "mode": 1
    }
  }
}
```