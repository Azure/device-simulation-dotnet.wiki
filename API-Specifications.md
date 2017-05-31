Service status
==============

Visibility: internal; Auth: not required

Request:
```
GET /v1/status
```

Response:
```
200 OK
Content-Type: application/JSON
```
```json
{
    "Name": "DeviceSimulation",
    "Status": "OK:...msg...|ERROR:...msg...",
    "CurrentTime": "datetime ...",
    "StartTime": "datetime ...",
    "UpTime": "timespan ...",
    "UID": "779e748b-fc97-4eb4-adcd-2fbe51df619c",
    "Properties": {
        "Simulation": "on|off"
    },
    "Dependencies": {
        "IoTHubManager": "OK:...msg...|ERROR:...msg...",
        "Storage": "OK:...msg...|ERROR:...msg..."
    },
    "$metadata": {
        "$type": "Status;v1",
        "$uri": "/v1/status"
    }
}
```

* Status: the message is optional
* UpTime: value specific to the process running, i.e. in case of multiple
  deployments each instance has a different uptime
* UID: a unique value in each instance, used mostly for logging correlation
* Properties: used only for debugging, free form entries
* Dependencies: health status of the internal dependencies, values used
  only for debugging

Get list of device types that can be simulated
==============================================

The list of device types is hardcoded in the service, via a list of
configuration files. To create a new device type, a configuration file is added
to the source code and the microservice is re-deployed.

Visibility: public; Auth: requires Viewer|Admin

Request:
```
GET /v1/devicetypes
```

Response:
```
200 OK
Content-Type: application/JSON
```
```json
{
  "Items": [
    {
      "Id": "11110000-1111-0000-0000-000011110000",
      "Version": "0.0.1",
      "Name": "Elevator",
      "Description": "Simulated Elevator with floor number sensor",
      "Protocol": "HTTP",
      "DeviceBehavior": {
        "get_current_floor": {
          "Type": "javascript",
          "Path": "elevator-position-sensor.js"
        },
        "do_elevator_go_down": {
          "Type": "javascript",
          "Path": "elevator-go-down-method.js"
        },
        "do_elevator_go_up": {
          "Type": "javascript",
          "Path": "elevator-go-up-method.js"
        }
      },
      "Telemetry": {
        "Messages": [
          {
            "Interval": 1000,
            "Message": "{\"current_floor\": ${get_current_floor.value}}",
            "MessageSchema": {
              "Format": "JSON",
              "Fields": {
                "current_floor": "Integer"
              }
            }
          }
        ]
      },
      "Methods": {
        "Start": {
          "Actions": [
            "${do_start}"
          ]
        }
      },
      "$metadata": {
        "$type": "DeviceType;1",
        "$uri": "/v1/devicetypes/11110000-1111-0000-0000-000011110000"
      }
    },
    {
      "Id": "22220000-2222-0000-0000-000022220000",
      "Version": "0.0.1",
      "Name": "Chiller",
      "Description": "Simulated Chiller with temperature and humidity sensors",
      "Protocol": "AMQP",
      "DeviceBehavior": {
        "get_random_temperature": {
          "Type": "javascript",
          "Path": "random-temperature-celsius-sensor.js"
        },
        "get_random_percentage": {
          "Type": "javascript",
          "Path": "random-percentage-sensor.js"
        },
        "get_power_source": {
          "Type": "javascript",
          "Path": "chiller-power-sensors.js"
        },
        "do_reboot": {
          "Type": "javascript",
          "Path": "chiller-reboot-method.js"
        },
        "do_upgrade": {
          "Type": "javascript",
          "Path": "chiller-upgrade-method.js"
        }
      },
      "Telemetry": {
        "Messages": [
          {
            "Interval": 15000,
            "Message": "{\"temperature\": ${get_random_temperature.value},\"t_unit\":\"C\",\"humidity\": ${get_random_percentage.value},\"h_unit\":\"%\",\"voltage\": ${get_power_source.voltage},\"v_unit\":\"${get_power_source.voltage_unit}\",\"power\": ${get_power_source.power},\"p_unit\":\"${get_power_source.power_unit}\"}",
            "MessageSchema": {
              "Format": "JSON",
              "Fields": {
                "temperature": "Double",
                "humidity": "Integer",
                "voltage": "Double",
                "power": "Double",
                "t_unit": "Text",
                "h_unit": "Text",
                "v_unit": "Text",
                "p_unit": "Text"
              }
            }
          }
        ]
      },
      "Methods": {
        "Reboot": {
          "Actions": [
            "${do_reboot}"
          ]
        },
        "Upgrade": {
          "Actions": [
            "${do_reboot}",
            "${do_upgrade}",
            "${do_reboot}"
          ]
        }
      },
      "$metadata": {
        "$type": "DeviceType;1",
        "$uri": "/v1/devicetypes/22220000-2222-0000-0000-000022220000"
      }
    }
  ],
  "$metadata": {
    "$type": "DeviceTypeList;1",
    "$uri": "/v1/devicetypes"
  }
}
```

Creating simulations
====================

Normally, when creating a simulation, a client doesn't need to speficy the
simuation Id, and the backend generates a random Id automatically.
However, the service allows to pass an explicit Id, which can be useful where
idempotent requests are preferred, e.g. in case of retriable requests.

### Creation with POST

When invoking the API using the POST HTTP method, the service will always
attempt to create a new simulation, with a random Id. Since the service allows
to create only one simulation, retrying the request will result in errors
once the first request has been successfully completed.

```
POST /v1/simulations

...data...
```

### Creation with PUT

Whe invoking the API using the PUT HTTP method, the service will attempt
to modify an existing simulation, creating a new one if the Id does not
match any existing simulation. When using PUT, the simulation Id is passed
through the URL. PUT requests are idempotent and don't generate errors when
retried (unless the payload differs during a retry, in which case the Etag
mismatch will generate an error).

```
PUT /v1/simulations/my-custom-id

...data...
```

Create default simulation
=========================

The default simulation can be created without passing any input data, in which
case the simulation created starts immediately. A client can however specify the
status explicitly if required, for example to create the simulation without
starting it. The format of the response remains the same.

Visibility: public; Auth: requires Viewer|Admin

### Case 1

Request:
```
POST /v1/simulations?template=default
Content-Type: application/json; charset=utf-8
```

### Case 2

Request:
```
POST /v1/simulations?template=default
Content-Type: application/json; charset=utf-8
```
```json
{ "Enabled": false }
```

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
{
  "Etag": "969ee1fb277640",
  "Id": "8ec9653b-973c-4220-81f1-e44e1c7f1617",
  "Enabled": true,
  "DeviceTypes": [
    {
      "Id": "11110000-1111-0000-0000-000011110000",
      "Count": 2
    },
    {
      "Id": "22220000-2222-0000-0000-000022220000",
      "Count": 2
    }
  ],
  "$metadata": {
    "$type": "Simulation;1",
    "$uri": "/v1/simulations/8ec9653b-973c-4220-81f1-e44e1c7f1617",
    "$version": "1",
    "$created": "2017-05-31T01:21:37+00:00",
    "$modified": "2017-05-31T01:21:37+00:00"
  }
}
```

Create simulation passing in a list of device types (with count)
================================================================

A client can create a simulation different from the default template, for
instance specifying which device types and how many devices to simulate.

Visibility: public; Auth: requires Viewer|Admin

Request:
```
POST /v1/simulations
Content-Type: application/json; charset=utf-8
```
```json
{
  "Enabled": true,
  "DeviceTypes": [
    {
      "Id": "11110000-1111-0000-0000-000011110000",
      "Count": 3
    },
    {
      "Id": "22220000-2222-0000-0000-000022220000",
      "Count": 1
    }
  ]
}
```

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
{
  "Etag": "cec0722b205740",
  "Id": "c61116d9-40ed-418b-8c1b-327dfabbc06e",
  "Enabled": true,
  "DeviceTypes": [
    {
      "Id": "11110000-1111-0000-0000-000011110000",
      "Count": 3
    },
    {
      "Id": "22220000-2222-0000-0000-000022220000",
      "Count": 1
    }
  ],
  "$metadata": {
    "$type": "Simulation;1",
    "$uri": "/v1/simulations/c61116d9-40ed-418b-8c1b-327dfabbc06e",
    "$version": "1",
    "$created": "2017-05-31T00:47:18+00:00",
    "$modified": "2017-05-31T00:47:18+00:00"
  }
}
```

Get details of the running simulation, incl. device types
=========================================================

Visibility: public; Auth: requires Viewer|Admin

Request:
```
GET /v1/simulations/21aa6478-b888-4c5d-8bf0-0dacaee99191
```

Response:
```
200 OK
Content-Type: application/json; charset=utf-8
```
```json
{
  "Etag": "cec0722b205740",
  "Id": "c61116d9-40ed-418b-8c1b-327dfabbc06e",
  "Enabled": true,
  "DeviceTypes": [
    {
      "Id": "11110000-1111-0000-0000-000011110000",
      "Count": 3
    },
    {
      "Id": "22220000-2222-0000-0000-000022220000",
      "Count": 1
    }
  ],
  "$metadata": {
    "$type": "Simulation;1",
    "$uri": "/v1/simulations/c61116d9-40ed-418b-8c1b-327dfabbc06e",
    "$version": "1",
    "$created": "2017-05-31T00:47:18+00:00",
    "$modified": "2017-05-31T00:47:18+00:00"
  }
}
```

Start simulation
================

In order to start a simulation, the `Enabled` property needs to be changed to
`true`. While it's possible to use the PUT HTTP method, and edit the entire
simulation object, the API supports also the PATCH HTTP method, so that a
client can send a smaller request. In both cases the client should send the
correct `Etag`, to manage the optimistic concurrency.

Visibility: public; Auth: requires Admin

Request:
```
PATCH /v1/simulation/21aa6478-b888-4c5d-8bf0-0dacaee99191
Content-Type: application/json; charset=utf-8
```
```json
{
  "Etag": "cec0722b205740",
  "Enabled": true
}
```

Response:
```
200 OK
Content-Type: application/JSON
```
```json
{
  "Etag": "8602d62c271760",
  "Id": "c61116d9-40ed-418b-8c1b-327dfabbc06e",
  "Enabled": true,
  "DeviceTypes": [
    {
      "Id": "11110000-1111-0000-0000-000011110000",
      "Count": 3
    },
    {
      "Id": "22220000-2222-0000-0000-000022220000",
      "Count": 1
    }
  ],
  "$metadata": {
    "$type": "Simulation;1",
    "$uri": "/v1/simulations/c61116d9-40ed-418b-8c1b-327dfabbc06e",
    "$version": "2",
    "$created": "2017-05-31T00:47:18+00:00",
    "$modified": "2017-05-31T00:47:18+00:00"
  }
}
```

Stop simulation
===============

In order to stop a simulation, the `Enabled` property needs to be changed to
`false`. While it's possible to use the PUT HTTP method, and edit the entire
simulation object, the API supports also the PATCH HTTP method, so that a
client can send a smaller request. In both cases the client should send the
correct `Etag`, to manage the optimistic concurrency.

Visibility: public; Auth: requires Admin

Request:
```
PATCH /v1/simulation/21aa6478-b888-4c5d-8bf0-0dacaee99191
Content-Type: application/json; charset=utf-8
```
```json
{
  "Etag": "8602d62c271760",
  "Enabled": false
}
```

Response:
```
200 OK
Content-Type: application/JSON
```
```json
{
  "Etag": "930a9aea201193",
  "Id": "21aa6478-b888-4c5d-8bf0-0dacaee99191",
  "Enabled": false,
  "DeviceTypes": [
    {
      "Id": "11110000-1111-0000-0000-000011110000",
      "Count": 3
    },
    {
      "Id": "22220000-2222-0000-0000-000022220000",
      "Count": 1
    }
  ],
  "$metadata": {
    "$type": "Simulation;1",
    "$uri": "/v1/simulations/c61116d9-40ed-418b-8c1b-327dfabbc06e",
    "$version": "3",
    "$created": "2017-05-31T00:47:18+00:00",
    "$modified": "2017-05-31T00:50:59+00:00"
  }
}
```
