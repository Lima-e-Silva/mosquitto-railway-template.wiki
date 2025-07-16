## Python

Install `paho-mqtt` using `pip install paho-mqtt`

Here is the code:

```py
import paho.mqtt.client as mqtt

MOSQUITTO_HOST = "anything.proxy.rlwy.net"  # MOSQUITTO_HOST variable in Railway
MOSQUITTO_PORT = 12345                      # MOSQUITTO_PORT variable in Railway
MOSQUITTO_USER = "admin"                    # MOSQUITTO_USER variable in Railway
MOSQUITTO_PASSWORD = "password"             # MOSQUITTO_PASSWORD variable in Railway
TOPIC = "your/topic"                        # The topic you want to publish a message
MESSAGE = "Hello, World!"                   # Message content

client = mqtt.Client()
client.username_pw_set(MOSQUITTO_USER, MOSQUITTO_PASSWORD)

try:
    client.connect(MOSQUITTO_HOST, MOSQUITTO_PORT)
    client.publish(
        TOPIC, MESSAGE, qos=0
    )  # You can learn more about 'Quality of Service' here: https://cedalo.com/blog/understanding-mqtt-qos/
    print("✅ Message Published!")
except Exception as e:
    print(f"❌ Error: {e}")
finally:
    client.disconnect()
```

This is just a simple demonstration, **DO NOT HARD CODE YOUR SECRETS**, a proper implementation requires Environment variables. Your production code must look like this:

```py
[...]
from os import getenv

MOSQUITTO_HOST = getenv("MOSQUITTO_HOST")
MOSQUITTO_PORT = getenv("MOSQUITTO_PORT")
[...]
```
