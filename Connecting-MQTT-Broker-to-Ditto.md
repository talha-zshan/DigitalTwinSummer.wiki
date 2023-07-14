# MQTT - Bidirectional

This setup is about how to communicate between device and solution in a two way pattern through Ditto using MQTT. This means we will have a policy, a thing and a MQTT connection to Ditto. When Ditto is set up and working, we will connect and IoT device ("e.g: ESP32+DHT11 board") and connect it to its digital twin via MQTT. 

A more thorough explanation of how to connect your iot device to ditto can be found [here](https://github.com/eclipse-ditto/ditto-examples/tree/master/mqtt-bidirectional). This link leads to the official ditto-examples repository and includes further examples of how ditto can be utilized.

## Connect Ditto to MQTT Broker

You can access the eclipse ditto explorer from [http://localhost:8080/](http://localhost:8080/)

You can now either use curl commands to call Ditto API Calls or access the OpenAPI documentation from the link above. For this setup and simplicity, we will utilize the OpenAPI documentation.

IMPORTANT: For this POC, login as basic ditto devop user

![image](https://github.com/talha-zshan/DigitalTwinSummer/assets/42223121/ca3fc1e3-1200-45f3-8064-c1b895305f2f)


1. Create a new policy

As stated in the [Eclipse Ditto HTTP API documentation](https://www.eclipse.dev/ditto/http-api-doc.html) we can create a new [policy](https://www.eclipse.dev/ditto/basic-policy.html) easily via the HTTP API. The policy determines who is allowed to access things in a given namespace.

The namespace is a string that you can choose yourself, but it has to be in the Java Package Notation - Example: org.eclipse or my.policy.beta etc.

For now we create a new policy via the following api route under **_Policies_**
![image](https://github.com/talha-zshan/DigitalTwinSummer/assets/42223121/1d278b9a-4fa9-4a1e-94ad-c504c770eaef)

As stated before, the namespace should follow the Java Package Notation. We can 
Add the following JSON as the payload and execute (this can be changed according to the needs)
```
'{
    "entries": {
        "owner": {
            "subjects": {
                "nginx:ditto": {
                    "type": "nginx basic auth user"
                }
            },
            "resources": {
                "thing:/": {
                    "grant": [
                        "READ","WRITE"
                    ],
                    "revoke": []
                },
                "policy:/": {
                    "grant": [
                        "READ","WRITE"
                    ],
                    "revoke": []
                },
                "message:/": {
                    "grant": [
                        "READ","WRITE"
                    ],
                    "revoke": []
                }
            }
        }
    }
}'
```

We have now created a policy for the user `ditto` that has read and write permissions to all things and messages under this policy and the policy itself.

1. Create your thing

With the created policy we can now go for our first thing. As stated above, we can use the HTTP API for this. The JSON payload format should look like this

```
'{
    "policyId": "my.test:policy",
    "attributes": {
        "name": "octopus",
        "type": "octopus board"
    },
    "features": {
        "temp_sensor": {
            "properties": {
                "value": 0
            }
        },
        "altitude": {
            "properties": {
                "value": 0
            }
        }
    }
}'
```