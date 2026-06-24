# OSI model
1. Physical Layer (PHY):
	its the lowest layer and transmits raw bits over physical medium, deals with hardware components and circuits like NIC, wires etc
	this layer defines the data rate, voltage levels, timing os signals
	basically ensuring that the binary data can be sent and recieved by converting it into a physical signal that can be transmitted in a transmission medium
	its implemented as an integrated circuit like Ethernet PHY which is interfaced with MI Interfaces to a a MAC chip 
	the Ethernet PHY is a chip that implements the hardware send and receive function of Ethernet frames

2. Data Link:
	it is the protocol layer, providing the procedure to transfer the data reliably (sometimes unreliably) and also correct errors that can occur in physical layer
	it packages raw bits from physical layer into frames adds error detection
	uses MAC addresses and controls the rate at which frames are sent (frame transition)
	it has sublayers in IEEE 802 networks:
	MAC (media access control) handles addressing and access to physical medium 
	LLC (logical link control) : provides interface to network layer 

3. Network Layer:
	responsible for variable length packets delivering accross one or more networks
	protocols at this layer like IP respond to a service requests from transport layer and sends to data link layer
	it also does packet forwarding, networks are often divided into subnetworks and there are routers in between, it forwards adn routes along the appropriate path ensuring packet travels across multiple networks

4. Transport Layer:
	ensures that data is delivered reliably, in order and without duplication, protocols like TCP and UDP sits here, uses ACK/NACK messages and automatic retransmission to recover lost or corrupted data
	it also does segmentation and manages the rate of data transmission to prevent the sender from overwhellming the recieevrs buffer (avoids buffer overflow)
	controls traffic entering the network to prevent congesstion collapse
	it also does multiplexing service, uses ports to distniguis multipleapplications on the same host 


5. Session Layer:
	The Session Layer ensures that communication between applications is organized, recoverable, and synchronized
	it basically manages and terminates sessions, a session is a semi permanent dialouge consisitng of req and responses
	so it establishes a session and when its idle for long time terminates it 
	provides synchronisation points in data stream so in case of failure, comms can resume from there
	full duplex or half duplex operation, it also reestablishes ongoing session if the underlying transport communication fails


6. Presentation Layer:
	ensures that the info send by application layer is readable by the application layer of the host, by converting standard formats, like even though HTTP is a application layer protocl it also does character encoding for conversion which is done in presentation layer
	Serialization of complex data structures into flat byte-strings (using mechanisms such as JSON) can be thought of as the key functionality of the presentation layer,
	compresision, encryption decryption is also done in this layer
	

7. Application Layer:
	interface between network services and applications, implements the communication protocol like HTTP, SSH, DNS etc
	in this layer applications meet the network, and responsile for process to process communication (not only to the host)
	and translates user action to netwrok requests
	in TCP IP suite, application layer and presentation layer is merged into a single layer

example :
we open some link, goal is to send http req from computer to server
{
lets see an HTTP request:
	browser says GET / HTTP/1.1 (send data to that computer on port 80)
	os takes over, "OK, you asked me to send this over a stream-oriented socket, and I’m going to use the TCP protocol to do that and ensure all the data arrives intact and in order."
	now os takes the data wraps it in _TCP Header_ now since we need to send this to some _ip address_ we use _IP protocol_ 
	so now entire _TCP-HTTP-Data_ and wraps IP around
	so now data looks like this _IP-TCP-HTTP-DATA_
	and if the ip is not reachable it sends to router and so on 
	in the end the sending os, it looks for the mac address(or ethernet address) and sends data like 
	_Ethernet-IP-TCP-HTTP-DATA_ 

computer with the destination, sees ethernet header and unwraps it11fi
}
- so here the get request was in application layer, 
- presentation layers takes the data converts and encyrption 
- then session layer establishes a session between browser and server using TLS handshake etc
- then transport layer segments the HTTP bytes into TCP segment and add TCP header
- in network layer IP bytes are added
- then the whole is encapuslated with ethernet header into a frame in data link layer 
- and its transmitted to the medium in physical layer by Network Interface card



# Pcap Analysis
after going into Monitoring Mode by using rfmon (aircrack-ng package) for some reason my NIC is not showing any packets, i suspects its a drivers issue, can fix in few hours but i feel taking a sample and analysing it is a better use of time for now

![[Pasted image 20251026163022.png | 500]]
radiotap header and radio information is added by NIC and tells the RSSI (Received Signal Strength Indicator), Channel and rate
it tells how and where our system received it 

802.11 Frame is the actual wifi transmission, for beacon frame (packets that essentially is like announcements) its a management frame that carries AP's identity and configuration
it has MAC header containing BSSID
in its frame body it has all info SSID, supported rates, channel, capabilities and security type
then at the end is error detection frame check sequence
![[Pasted image 20251026163654.png | 500]]

beacon frame essentially let all nearby devices know that theres an AP and lets other deivces sync its clock with AP

|Field|Value|Meaning / Extraction|
|---|---|---|
|**Encapsulation**|Radiotap + 802.11|Standard Wi-Fi capture format|
|**PHY Type**|802.11b (HR/DSSS)|The physical layer type|
|**SSID**|“Coherer”|Network name (Dot11Elt ID 0)|
|**BSSID**|`00:0c:41:82:b2:55`|AP MAC address|
|**Channel**|1 (2412 MHz)|Extract from DS Parameter set|
|**Signal Strength**|41 dB|From `dB antenna signal` field in Radiotap|
|**Supported Rates**|1, 2, 5.5, 11, 18, 24, 36, 54 Mbps|From `Dot11Elt` ID 1 and 50|
|**RSN/WPA Info**|WPA & RSN both present|Security info: TKIP, AES, PSK|
|**Operating Band**|2.4 GHz|Derived from channel 1|
|**Channel Width**|20 MHz|Implicit from ERP/802.11b/g|
this is essentially what we need to find using the script i just pulled it our from wireshark 

#### script
```python
from scapy.all import rdpcap, Dot11, Dot11Elt, Dot11Beacon, RadioTap
from collections import defaultdict

pcap_file = "/home/specapoorv/Downloads/wpa-Induction.pcap"

def get_band(channel):
if channel is None:
return "Unknown"
if channel <= 14:
return "2.4 GHz"
elif 36 <= channel <= 165:
return "5 GHz"
return "Unknown"

packets = rdpcap(pcap_file)
networks = {}
rssi_values = defaultdict(list)

for pkt in packets:
if pkt.haslayer(Dot11) and pkt.type == 0 and pkt.subtype in [8, 5]:
bssid = pkt.addr3
ssid = None
channel = None
proto = "802.11a/b/g"
bandwidth = "20 MHz"

elt = pkt.getlayer(Dot11Elt)
while elt:
if elt.ID == 0:
ssid = elt.info.decode(errors="ignore")
elif elt.ID == 3:
channel = elt.info[0]
elif elt.ID == 50:
proto = "802.11n"
bandwidth = "20/40 MHz"
elif elt.ID in [191, 192]:
proto = "802.11ac"
bandwidth = "80 MHz"
elt = elt.payload.getlayer(Dot11Elt)

rssi = None
if pkt.haslayer(RadioTap):
try:
rssi = pkt[RadioTap].dB_AntSignal
except:
pass
if rssi is not None:
rssi_values[bssid].append(rssi)

networks[bssid] = {
"SSID": ssid or "<hidden>",
"Protocol": proto,
"Channel": channel,
"Band": get_band(channel),
"Bandwidth": bandwidth,
}

for bssid, info in networks.items():
vals = rssi_values.get(bssid, [])
avg = round(sum(vals) / len(vals), 2) if vals else None
info["Average RSSI (dBm)"] = avg

sorted_networks = sorted(networks.items(), key=lambda kv: (kv[1]["Average RSSI (dBm)"] or -999), reverse=True)


print(f"{'SSID':<25} {'BSSID':<20} {'Proto':<10} {'Ch':<4} {'Band':<8} {'BW':<10} {'Avg RSSI (dBm)':<15}")

print("-" * 100)

for bssid, info in sorted_networks:

print(f"{info['SSID']:<25} {bssid:<20} {info['Protocol']:<10} "

f"{str(info['Channel']):<4} {info['Band']:<8} {info['Bandwidth']:<10} "

f"{str(info['Average RSSI (dBm)']):<15}")
```

