# WireShark
This project explores network protocols and traffic analysis using Wireshark. I performed a traceroute and connectivity testing to analyze ICMP payloads, packet length, and hop counts . Technical work included investigating TTL values, ARP broadcasts, and QUIC/UDP connections to understand real-time network behavior



## Lab Instructions
1. Select the adapter wireshark recommends. You should see something like this next to the right one. Don’t pick the Adapter for loopback capture! 

image.png

2. Wireshark should begin to capture network traffic!

3. Open CMD on Windows. Enter ‘ipconfig’. You’ll see the following:

image.png

4. OR Open Terminal on Mac OS. Enter ‘ifconfig’. You will see something similar! The IP address is called 'inet' under 'en0'.

5. Take a screenshot of the ipconfig/ifconfig output and include it in your document.

6. Once you get your IP address, drop it into the wireshark filter. Replace the IP address with yours!

ip.dst==000.000.000.000 or ip.src==000.000.000.000
image.png

7. Next, take a screenshot of wireshark and drop it into your document. It should show the filter and some packets!

8. Stream a video. Can you find the traffic? Describe it. HINT: You should see UDP or QUIC.

9. Go back to CMD or the terminal. Use tracert (Windows) or traceroute (Mac) and pick one of the IP addresses from source or destination that isn’t your own.

10. Include the screenshot in your document! Below is what I got.

image.png

 

Part 2 – Ping/Traceroute Packets
Run tracert/traceroute again. Pick any IP address (or use a URL).
Set up the following filter in Wireshark (use your IP address here, it should be the same as the last filter):
(ip.dst==000.000.000.000 or ip.src==000.000.000.000) and icmp
What do you see? Include a screenshot.
 

Answer the following questions:

What’s does the value and length of the data portion of the packet look like?
Why is the value appropriate for this packet?
How many ‘hops’ did the packet take?
 

Run the following on CMD/Terminal. You’ll see something like this. 
ping www.google.com
image.png

5. Now open wireshark and look at the packets.

 

Answer the following questions.

What is the value and length of the data portion of the packet? Be sure to check the data in two different places!
What are the differences and similarities with the tracert/traceroute capture?
Do you notice anything else interesting on your network?
