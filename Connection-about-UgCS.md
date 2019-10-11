<br>
<p align="center">
 :bell: <b>ATTENTION</b> :bell:<br>
 All devices must be connected to the same network.<br>
 The official UgCS Developers recommend networking through smartphone's <b>hotspots<b>.
</p>

<br><br>

## Things that you will prepare

## Setting Drone 

## Connect UgCS and DJI Phantom 2
1. Create a hotsopt on the Android device
2. Connect laptop to the created hotspot. Wait until laptop gets IP address assigned.
3. Start **UgCS for DJI** on the Android device. Start **UgCS** desktop on the laptop.<br>
   ![KakaoTalk_20191011_141844125_01](https://user-images.githubusercontent.com/38516906/66677747-57fc7f80-ec38-11e9-8dff-d4017e9df156.jpg)
   <br>If the connection is **_not set automatically_** then do following:<br>
   * On Windows run terminal (cmd) and ping tablet's IP address to check connection.<br>
     (On macOS: Application > Utilites > Terminal.app)<br>
     To get IP address open Settings in **UgCS for DJI**.<br>
     Tablet's IP address is shown in field Network.
     ![KakaoTalk_20191011_141844125_04](https://user-images.githubusercontent.com/38516906/66675233-e837c600-ec32-11e9-84ec-58d50fb49a78.jpg)

     If the ping is like in the example then perform next step.
     ```
     C:\Users\username>ping 192.168.43.1     // ping {IP_ADDRESS}
     
     Pinging 192.168.43.1 with 32 bytes of data:
     Reply from 192.168.43.1: bytes=32 time=1ms TTL=64
     Reply from 192.168.43.1: bytes=32 time=2ms TTL=64
     Reply from 192.168.43.1: bytes=32 time=2ms TTL=64
     Reply from 192.168.43.1: bytes=32 time=1ms TTL=64

     Ping statistics for 192.168.43.1:
         Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
     Approximate round trip times in milli-seconds:
         Minimum = 1ms, Maximum = 2ms, Average = 1ms
     ```     
   * In UgCS desktop create new VSM: click ```Main menu``` -> ```Configuration``` -> ```VSM``` -> click ```Add```<br>
     Set Name, Host = IP address and Port.
     ![download](https://user-images.githubusercontent.com/38516906/66676427-6f863900-ec35-11e9-9596-68c1d6ae1f6d.jpg)
     The IP address and Port can be found in Settings of UgCS for DJI:
     ![KakaoTalk_20191011_141844125_04](https://user-images.githubusercontent.com/38516906/66676646-fc30f700-ec35-11e9-85ca-394189b3fa2a.jpg)

   * Wait for about 2 minutes. Afterwards, check if the drone is connected to UgCS desktop:
     * Vehicle card will be added (upper left corner)
     * Vehicle will be in the list in ```Main menu``` -> ```Vehicles``` -> ```Uplink connected / Downlink connected```