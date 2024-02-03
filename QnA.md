## Questions and Answers


# ASMV Sideburns Technical Q&A

### Q1: What is the default UDP configuration for the ASMV Sideburns?
**A1:** The UDP is set to 192.168.191.86, which is a Zerotier Black-hole. This setting is crucial and should not be changed unless in an emergency.

### Q2: How should a TCP connection be established with the ASMV Sideburns?
**A2:** For TCP connections, use the module’s IP address on port 63186. This ensures a stable and secure connection.

### Q3: What are the instructions regarding the use of a VPN with ASMV Sideburns?
**A3:** A VPN is integral for secure operation. The manual specifies using Zerotier VPN infrastructure, with a strict warning against using public IP addresses to avoid cyber risks.

### Q4: How does the ASMV Sideburns handle data retention?
**A4:** The module records all logs and transactions for a period of six months. Adjustments to this policy can be made upon request.

### Q5: What are the considerations for the hotspot settings of the ASMV Sideburns?
**A5:** The module offers three modes: WIFI + Auto-Hotspot, Hotspot only, and WIFI only. The preferred setting is Auto-Hotspot for its flexibility and reliability.

### Q6: What should be considered when setting up the telemetry for ASMV Sideburns?
**A6:** The default setting for telemetry is Telem2 (Serial2). Telem1 corresponds to Serial1. The manual provides a link for more detailed information on these settings.

### Q7: How should the sonar settings be configured?
**A7:** The manual advises keeping the Frequency Response Specification (FRS) at 17hz. Other parameters depend on the physical position of the sonars and their I2C port address.
## # ## # # 