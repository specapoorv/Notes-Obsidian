```python
from scapy.all import Ether, sendp
import time

DEST_MAC = "xx:xx:xx:xx:xx:xx"  # change this your devices mac address
INTERFACE = "eth0"  # Change this to senders eth interface name

while True:
    frame = Ether(dst=DEST_MAC, src="aa:bb:cc:dd:ee:ff", type=0x1234) / b"Hello from sender!"
    sendp(frame, iface=INTERFACE, verbose=False)
    print("sending")
    time.sleep(1)

```

and reciever can do like this 
```python
from scapy.all import sniff, Ether

INTERFACE = "eth0"  
def handle_packet(pkt):
    if Ether in pkt and pkt.type == 0x1234:
        print(f"received frame: {pkt[Ether].payload.load.decode()} from {pkt.src}")

print("listening")
sniff(iface=INTERFACE, prn=handle_packet, store=False)

```

