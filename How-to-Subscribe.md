## Python

Install `paho-mqtt` using `pip install paho-mqtt`

Here is the code:

```py
import paho.mqtt.client as mqtt

MOSQUITTO_HOST = "anything.proxy.rlwy.net"  # MOSQUITTO_TCP_HOST variable in Railway
MOSQUITTO_PORT = 12345                      # MOSQUITTO_TCP_PORT variable in Railway
MOSQUITTO_USER = "admin"                    # MOSQUITTO_USER variable in Railway
MOSQUITTO_PASSWORD = "password"             # MOSQUITTO_PASSWORD variable in Railway
TOPIC = "your/topic"                        # The topic you want to subscribe
CLIENT_ID = "service-id"                    # Client identifier (optional)

# On connection callback
def on_connect(client, userdata, flags, rc):
    if rc == 0:
        print("✅ Connected")
        client.subscribe(TOPIC, qos=0) # You can learn more about 'Quality of Service' here: https://cedalo.com/blog/understanding-mqtt-qos/
    else:
        print(f"❌ Error: {rc}")

# On message callback
def on_message(client, userdata, msg):
    print(f"\n📬 New Message [QoS={msg.qos}]:")
    print(f"Topic: {msg.topic}")
    print(f"Content: {msg.payload.decode()}")

# Configuração do cliente
client = mqtt.Client(client_id=CLIENT_ID, clean_session=True)
client.username_pw_set(MOSQUITTO_USER, MOSQUITTO_PASSWORD)
client.on_connect = on_connect
client.on_message = on_message

try:
    print(f"🔗 Connecting to {MOSQUITTO_HOST}:{MOSQUITTO_PORT}...")
    client.connect(MOSQUITTO_HOST, MOSQUITTO_PORT, keepalive=60)
    client.loop_forever()  # Keep listening
except KeyboardInterrupt:
    print("\n🔗 Disconnecting...")
    client.disconnect()
except Exception as e:
    print(f"❌ Error: {e}")
```

This is just a simple demonstration, **DO NOT HARD CODE YOUR SECRETS**, a proper implementation requires Environment variables. Your production code must look like this:

```py
[...]
from os import getenv

MOSQUITTO_HOST = getenv("MOSQUITTO_HOST")
MOSQUITTO_PORT = getenv("MOSQUITTO_PORT")
[...]
```

If you want to use websockets instead TCP, here is an equivalent example:

```py
import ssl

import paho.mqtt.client as mqtt

MOSQUITTO_HOST = "anything.proxy.rlwy.net"  # MOSQUITTO_WS_HOST variable in Railway
MOSQUITTO_PORT = 12345                      # MOSQUITTO_WS_PORT variable in Railway. Always 443.
MOSQUITTO_USER = "admin"                    # MOSQUITTO_USER variable in Railway
MOSQUITTO_PASSWORD = "password"             # MOSQUITTO_PASSWORD variable in Railway
TOPIC = "your/topic"                        # The topic you want to subscribe
CLIENT_ID = "service-id"                    # Client identifier (optional)

# On connection callback
def on_connect(client, userdata, flags, rc):
    if rc == 0:
        print("✅ Connected")
        client.subscribe(TOPIC, qos=0) # You can learn more about 'Quality of Service' here: https://cedalo.com/blog/understanding-mqtt-qos/
    else:
        print(f"❌ Error: {rc}")

# On message callback
def on_message(client, userdata, msg):
    print(f"\n📬 New Message [QoS={msg.qos}]:")
    print(f"Topic: {msg.topic}")
    print(f"Content: {msg.payload.decode()}")

# Configuração do cliente
client = mqtt.Client(client_id=CLIENT_ID, clean_session=True, transport="websockets")
client.ws_set_options(path="/", headers=None)
client.tls_set(cert_reqs=ssl.CERT_NONE, tls_version=ssl.PROTOCOL_TLSv1_2)
client.username_pw_set(MOSQUITTO_USER, MOSQUITTO_PASSWORD)
client.on_connect = on_connect
client.on_message = on_message

try:
    print(f"🔗 Connecting to {MOSQUITTO_HOST}:{MOSQUITTO_PORT}...")
    client.connect(MOSQUITTO_HOST, MOSQUITTO_PORT, keepalive=60)
    client.loop_forever()  # Keep listening
except KeyboardInterrupt:
    print("\n🔗 Disconnecting...")
    client.disconnect()
except Exception as e:
    print(f"❌ Error: {e}")
```