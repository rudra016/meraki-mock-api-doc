
# Mock Meraki API Mock Documentation (T3 Ops)

**Goal**  
This spec lists the **exact endpoints**, **auth**, **params**, and **mock responses** (success + error + edge cases) that our agent will use for iPad support across properties.

---


> Base URL : `https://api.meraki.com/api/v1`  


**Auth Header (always):**
~~~
Authorization: Bearer <MERAKI_API_KEY>  
Content-Type: application/json
~~~

**Rate Limit to simulate:** `10 req/sec/org` with `Retry-After` on 429.

---

## Endpoint Set (agent-critical)

### 1) Checking iPad device status across properties
Use SM devices with selective fields for health and connectivity.

####  1.1 List SM Devices (with health/connectivity)
- **GET** `/networks/{networkId}/sm/devices`
- **Path Params:** networkId
-  **Headers:** Authorization
- **Query:** repeatable `fields` (recommended)
--`lastConnected`, `tags`,  `batteryEstCharge`, `ip`, `publicIp`, `ssid`, `simCarrierNetwork`, `cellularDataUsed`, `availableDeviceCapacity`, `deviceCapacity` 
- **200 (multi-device, mixed states)**
~~~
[
  {
    "id":"sm_dev_101",
    "name":"iPad-Lobby-A",
    "uuid":"1111-2222-3333-4444",
	"tags": [ "Lobby" ],
    "lastConnected":"2025-10-29T14:21:03Z",
	"osName": "iOS 9.3.5",
    "batteryEstCharge":87,
    "ip":"10.10.20.14",
    "publicIp":"34.87.12.9",
    "ssid":"PattyGuest",
    "simCarrierNetwork":null,
    "cellularDataUsed":0,
    "availableDeviceCapacity":21.8,
    "deviceCapacity":32
  },
  {
    "id":"sm_dev_102",
    "name":"iPad-Gym-Kiosk",
    "uuid":"aaaa-bbbb-cccc-dddd",
    "lastConnected":"2025-10-28T02:02:10Z",
	"tags": [ "Gym" ],
    "batteryEstCharge":12,
    "ip":null,
	"osName": "iOS 9.3.5",
    "publicIp":null,
    "ssid":null,
    "simCarrierNetwork":"Verizon",
    "cellularDataUsed":45832123,
    "availableDeviceCapacity":2.3,
    "deviceCapacity":64
  }
]
~~~
- **Edge cases**

	- **Offline device**: `lastConnected` older than threshold, `ip/null`, empty `ssid`
    
	- **Empty results (no SM)** `[]`
 
 - **429**
    
	`{"errors":["Rate limit exceeded"],"retryAfter":2}` 

- **500**
    `{"errors":["Internal error id abc-123"]}`

### 2) Diagnosing network connectivity issues
Use network clients for recent network-side visibility.
#### 2.1 List Network Clients (recent)

-   **GET** `/networks/{networkId}/clients`
 - **Path Params:** networkId
-   **Headers:** Authorization
-   **Query:** `timespan` (seconds, opt), `perPage` (opt)
-   **200**
~~~
[
  {
    "id":"cl_9001",
    "description":"iPad-Lobby-A",
    "mac":"F4:5C:89:12:34:56",
    "ip":"10.10.20.14",
    "ssid":"PattyGuest",
    "status":"Online",
	"firstSeen": 1518365681,
    "lastSeen": 1526087474,
	"smInstalled": true,
    "manufacturer": "Apple",
    "usage":{"sent":1234567,"recv":987654}
  },
  {
    "id":"cl_9002",
    "description":"iPad-Gym-Kiosk",
    "mac":"F4:5C:89:AA:BB:CC",
    "ip":null,
    "ssid":null,
    "firstSeen": 151836281,
    "lastSeen": 1526081274,
	"smInstalled": true,
    "status":"Offline",
    "usage":{"sent":0,"recv":0}
  }
]
~~~
-   **Edge:** device not present → empty array
    
-   **404**
	`{"errors":["Network not found"]}`

### 3) Retrieving device configuration and app status
#### 3.1 Installed Configuration Profiles

-   **GET** `/networks/{networkId}/sm/devices/{deviceId}/deviceProfiles`
- **Path Params:** networkId, deviceId
-   **Headers:** Authorization
-   **200**
~~~
[
  {
    "deviceId": "sm_dev_101",
    "id": "prf_wifi_001",
    "isEncrypted": true,
    "isManaged": true,
    "profileData": "{\"SSID\":\"PattyGuest\",\"hidden\":false}",
    "profileIdentifier": "com.patty.wifi",
    "name": "WiFi – PattyGuest",
    "version": "1.0.5"
  },
  {
    "deviceId": "sm_dev_101",
    "id": "prf_restr_002",
    "isEncrypted": true,
    "isManaged": true,
    "profileData": "{\"camera\":false,\"safari\":true}",
    "profileIdentifier": "com.patty.restrictions",
    "name": "Restrictions – Lobby",
    "version": "4.3.1"
  }
]
~~~
 - **Edge:** none installed
 -  **404**
	   `{"errors":["Device not found"]}`

#### 3.2 Effective Restrictions (sanity check)

-   **GET** `/networks/{networkId}/sm/devices/{deviceId}/restrictions`
- **Path Params:** networkId, deviceId
-   **Headers:** Authorization
-   **200**
~~~
{
  "restrictions": [
    {
      "profile": "com.patty.pos"
    }
  ]
}
~~~
#### 3.3 Installed Apps + Status

-   **GET** `/networks/{networkId}/sm/devices/{deviceId}/softwares`
- **Path Params:** networkId, deviceId
-   **Headers:** Authorization
-   **200**
~~~
[
  {
    "appId": "com.patty.pos",
    "bundleSize": 204857600,
    "createdAt": "2025-09-15T10:00:00Z",
    "deviceId": "sm_dev_101",
    "dynamicSize": 157286400,
    "id": "soft_987654321",
    "identifier": "com.patty.pos",
    "installedAt": "2025-10-25T09:45:00Z",
    "toInstall": false,
    "iosRedemptionCode": false,
    "isManaged": true,
    "itunesId": "1234567890",
    "licenseKey": null,
    "name": "Patty POS",
    "path": null,
    "redemptionCode": null,
    "shortVersion": "3.2",
    "status": "installed",
    "toUninstall": false,
    "uninstalledAt": null,
    "updatedAt": "2025-10-29T12:00:00Z",
    "vendor": "Patty Software Inc",
    "version": "3.2.1"
  },
  {
    "appId": "com.patty.forms",
    "bundleSize": null,
    "createdAt": "2025-10-28T10:00:00Z",
    "deviceId": "sm_dev_101",
    "dynamicSize": null,
    "id": "soft_543210987",
    "identifier": "com.patty.forms",
    "installedAt": null,
    "toInstall": true,
    "iosRedemptionCode": false,
    "isManaged": true,
    "itunesId": null,
    "licenseKey": null,
    "name": "Patty Forms",
    "path": null,
    "redemptionCode": null,
    "shortVersion": null,
    "status": "toInstall",
    "toUninstall": false,
    "uninstalledAt": null,
    "updatedAt": "2025-10-29T08:30:00Z",
    "vendor": "Patty Software Inc",
    "version": null
  }
]
~~~
 -  **404**
	   `{"errors":["Device not found"]}`

### 4) Executing remote reboots

#### 4.1 Reboot SM Devices (bulk or single)

-   **POST** `/networks/{networkId}/sm/devices/reboot`
- **Path Params:** networkId
    
-   **Body:**
~~~
{
  "ids":["101","102"]
  "serials": ["Q2XX-ABCD-1234"],
  "wifiMacs":  [  "00:11:22:33:44:55"  ],
  "scope":  [  "withAny",  "tag1",  "tag2"  ],
  "notifyUser":  true,  
  "rebuildKernelCache":  true,  
  "requestRequiresNetworkTether":  true
}
~~~
-   **200**
~~~
{  "ids":  [  "1284392014819",  "2983092129865"  ]  }
~~~
-   **Edge:** offline device → still 200 queued, but delayed execution.
    
-   **429**
`{"errors":["Rate limit exceeded"],"retryAfter":3}` 

-   **500**
`{"errors":["Unable to queue reboot for id 102"]}`

### 5) Managing device settings remotely
Modify the fields of a device

#### 5.1 Update Device Fields (metadata)

-   **PUT** `/networks/{networkId}/sm/devices/fields`
- **Path Params:** networkId
-   **Body**
~~~
{  
	"wifiMac":  "00:11:22:33:44:55",  
	"id":  "1284392014819",  
	"serial":  "Q2XX-ABCD-1234",  
	"deviceFields":  
	{  
	"name":  "iPad-Lobby-A-RENAMED",  
	"notes":  "Property SF Tower A – Lobby"  
	}  
}
~~~
-   **200**
~~~
[  
	{  
	"id":  "1284392014819",  
	"name":  "iPad-Lobby-A-RENAMED",  
	"wifiMac":  "00:11:22:33:44:55",  
	"serial":  "Q2XX-ABCD-1234",  
	"notes":  "Property SF Tower A – Lobby" 
	}  
]
~~~
### 6) App lifecycle: install / uninstall

#### 6.1 Install App

-   **POST** `/networks/{networkId}/sm/devices/{deviceId}/installApps`
-    **Headers:** Authorization
    
-   **Body**
~~~
{  
	"appIds":  [  "com.patty.pos", "1284392014819" ],  
	"force":  false 
}
~~~
-   **201**
~~~
{}
~~~ 

-   **401**
`{"errors":["Unauthorized"]}` 

-   **404**
`{"errors":["Device or App not found"]}`

#### 6.2 Uninstall App

-   **POST** `/networks/{networkId}/sm/devices/{deviceId}/uninstallApps`
-    **Headers:** Authorization
    
-   **Body**
~~~
{  
	"appIds":  [  "com.patty.pos", "1284392014819" ]
}
~~~
-   **201**
~~~
{}
~~~ 

-   **401**
`{"errors":["Unauthorized"]}` 

-   **404**
`{"errors":["Device or App not found"]}`

## Agent Decision Intents

1.  **“Is device online?”**
    
    -   Compute from `lastConnected` staleness threshold (e.g., ≤ 5 min = online)
        
2.  **“Diagnose network issues”**
    
    -   Compare SM device IP/SSID vs `/clients` presence; if missing, instruct on-site to check WiFi/AP
        
3.  **“Remediate app issues”**
    
    -   `softwares` shows stale `toInstall`/`toUpdate` → trigger `apps/install`
        
4.  **“Low battery / storage”**
    
    -   From `batteryEstCharge` & `availableDeviceCapacity`, give action plan
        
5.  **“Execute reboot and verify”**
    
    -   Call reboot; then poll `lastConnected` and `softwares` to confirm recovery

## Error Catalog 

### 401 Unauthorized

`{"errors":["Invalid API key or missing Authorization header"]}` 

### 404 Not Found

`{"errors":["Resource not found"]}` 

### 409 Conflict (bad state)

`{"errors":["Device not enrolled in Systems Manager"]}` 

### 429 Rate Limit

Headers: `Retry-After: 2`

`{"errors":["Rate limit exceeded"],"retryAfter":2}` 

### 500 Server Error

`{"errors":["Internal server error id=xyz-999"]}`
