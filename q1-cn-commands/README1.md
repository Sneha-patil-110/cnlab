
# Computer Networks – Important 20 Commands

This README contains 20 important Computer Networks commands used in Linux and Windows, along with their explanations, syntax and uses.

---

## 1. ipconfig

**Explanation:** Displays the IP configuration of a computer.

**Syntax:**
```bash
ipconfig
```

**Use:** To check the IP address, subnet mask and default gateway in Windows.

---

## 2. ifconfig

**Explanation:** Displays and configures network interfaces in Linux.

**Syntax:**
```bash
ifconfig
```

**Use:** To check the IP address and network interface details.

---

## 3. ip addr

**Explanation:** Displays the IP addresses assigned to network interfaces.

**Syntax:**
```bash
ip addr
```

**Use:** To view IPv4 and IPv6 addresses in Linux.

---

## 4. hostname

**Explanation:** Displays the name of the computer.

**Syntax:**
```bash
hostname
```

**Use:** To identify a computer on a network.

---

## 5. hostname -I

**Explanation:** Displays the IP addresses assigned to the system.

**Syntax:**
```bash
hostname -I
```

**Use:** To quickly find the system's IP address in Linux.

---

## 6. ping

**Explanation:** Checks whether another device is reachable over a network.

**Syntax:**
```bash
ping google.com
```

**Use:** To test network connectivity and check response time.

---

## 7. traceroute

**Explanation:** Displays the path taken by packets to reach a destination.

**Syntax:**
```bash
traceroute google.com
```

**Use:** To identify network hops between the source and destination.

---

## 8. tracepath

**Explanation:** Traces the network path and helps identify the Path MTU.

**Syntax:**
```bash
tracepath google.com
```

**Use:** To troubleshoot routing and packet-size-related network problems.

---

## 9. mtr

**Explanation:** Combines the functionality of ping and traceroute.

**Syntax:**
```bash
mtr google.com
```

**Use:** To monitor packet loss and network latency across different network hops.

---

## 10. iftop

**Explanation:** Displays real-time network bandwidth usage.

**Syntax:**
```bash
sudo iftop
```

**Use:** To monitor incoming and outgoing network traffic and identify connections using bandwidth.

---

## 11. ip route

**Explanation:** Displays the routing table of the system.

**Syntax:**
```bash
ip route
```

**Use:** To check available network routes and the default gateway.

---

## 12. arp

**Explanation:** Displays the mapping between IP addresses and MAC addresses.

**Syntax:**
```bash
arp -a
```

**Use:** To view IP-to-MAC address mappings stored in the ARP cache.

---

## 13. nslookup

**Explanation:** Finds the IP address associated with a domain name using DNS.

**Syntax:**
```bash
nslookup google.com
```

**Use:** To perform DNS lookups and troubleshoot DNS problems.

---

## 14. netstat

**Explanation:** Displays network connections, listening ports and network statistics.

**Syntax:**
```bash
netstat -an
```

**Use:** To check active network connections and listening ports.

---

## 15. tcpdump

**Explanation:** Captures and displays network packets travelling through an interface.

**Syntax:**
```bash
sudo tcpdump -i any
```

**Use:** To capture and analyze network traffic for troubleshooting.

---

## 16. ssh

**Explanation:** Provides secure remote login and communication between computers.

**Syntax:**
```bash
ssh username@IP_address
```

**Use:** To remotely access and manage another computer securely.

---

## 17. nmap

**Explanation:** Scans a network to discover devices, open ports and running services.

**Syntax:**
```bash
nmap 192.168.1.1
```

**Use:** To discover active devices and identify open ports on an authorized network.

---

## 18. iptables

**Explanation:** Manages firewall rules to control incoming and outgoing network traffic.

**Syntax:**
```bash
sudo iptables -L
```

**Use:** To view firewall rules and manage network traffic filtering.

---

## 19. nftables

**Explanation:** Provides a modern Linux framework for configuring firewall rules.

**Syntax:**
```bash
sudo nft list ruleset
```

**Use:** To view and manage firewall rules in Linux.

---

## 20. curl

**Explanation:** Transfers data between a computer and a server using URLs.

**Syntax:**
```bash
curl https://google.com
```

**Use:** To test HTTP/HTTPS connectivity and retrieve data from web servers.

---

# Quick Revision Table

| No. | Command | Main Purpose |
|---|---|---|
| 1 | ipconfig | IP configuration in Windows |
| 2 | ifconfig | Network interface details |
| 3 | ip addr | Display IP addresses |
| 4 | hostname | Display computer name |
| 5 | hostname -I | Display system IP |
| 6 | ping | Test connectivity |
| 7 | traceroute | Trace network path |
| 8 | tracepath | Trace path and MTU |
| 9 | mtr | Monitor packet loss and latency |
| 10 | iftop | Monitor bandwidth |
| 11 | ip route | Display routing table |
| 12 | arp | IP-to-MAC mapping |
| 13 | nslookup | DNS lookup |
| 14 | netstat | Network connections |
| 15 | tcpdump | Capture network packets |
| 16 | ssh | Secure remote login |
| 17 | nmap | Network and port scanning |
| 18 | iptables | Firewall management |
| 19 | nftables | Modern firewall management |
| 20 | curl | Transfer data using URLs |

---

# Important Notes

1. `ipconfig` is a Windows command. Its common Linux alternative is `ip addr`.

2. `tracert` is the Windows equivalent of Linux `traceroute`.

3. Some Linux commands such as `iftop`, `mtr`, `tcpdump` and `nmap` may require separate installation.

4. Commands using `sudo` require appropriate administrator permissions.

5. `iptables` and `nftables` are firewall management tools.

6. Use network scanning and packet capturing commands only on networks you are authorized to test.

---

**End of Computer Networks Commands**

WIRESHARK
#include <stdio.h>
#include <stdlib.h>
#include <pcap.h>
#include <arpa/inet.h>
#include <netinet/ip.h>
#include <netinet/tcp.h>
#include <net/ethernet.h>

void packet_handler(unsigned char *args,
                    const struct pcap_pkthdr *header,
                    const unsigned char *packet)
{
    struct ether_header *eth;
    struct ip *ip_header;
    struct tcphdr *tcp;

    int ethernet_len = sizeof(struct ether_header);

    if (header->caplen < ethernet_len)
        return;

    eth = (struct ether_header *)packet;

    if (ntohs(eth->ether_type) != ETHERTYPE_IP)
        return;

    ip_header = (struct ip *)(packet + ethernet_len);

    int ip_len = ip_header->ip_hl * 4;

    if (ip_header->ip_v != 4 ||
        ip_header->ip_p != IPPROTO_TCP ||
        ip_len < 20 ||
        header->caplen < ethernet_len + ip_len + 20)
        return;

    tcp = (struct tcphdr *)(packet + ethernet_len + ip_len);

    printf("\n========== TCP PACKET ANALYSIS ==========\n");

    printf("\nPacket Length     : %u bytes\n", header->len);

    printf("\n--- IP DETAILS ---\n");
    printf("Source IP         : %s\n",
           inet_ntoa(ip_header->ip_src));
    printf("Destination IP    : %s\n",
           inet_ntoa(ip_header->ip_dst));

    printf("\n--- TCP HEADER ---\n");
    printf("Source Port       : %u\n", ntohs(tcp->source));
    printf("Destination Port  : %u\n", ntohs(tcp->dest));
    printf("Sequence Number   : %u\n", ntohl(tcp->seq));
    printf("Acknowledgment No.: %u\n", ntohl(tcp->ack_seq));
    printf("Header Length     : %d bytes\n", tcp->doff * 4);
    printf("Window Size       : %u\n", ntohs(tcp->window));
    printf("Checksum          : 0x%04X\n", ntohs(tcp->check));

    printf("\n--- TCP FLAGS ---\n");
    printf("SYN : %d\n", tcp->syn);
    printf("ACK : %d\n", tcp->ack);
    printf("FIN : %d\n", tcp->fin);
    printf("RST : %d\n", tcp->rst);
    printf("PSH : %d\n", tcp->psh);
    printf("URG : %d\n", tcp->urg);

    printf("=========================================\n");
}

int main()
{
    pcap_t *handle;
    char error_buffer[PCAP_ERRBUF_SIZE];
    char *device;

    device = pcap_lookupdev(error_buffer);

    if (device == NULL) {
        printf("Device Error: %s\n", error_buffer);
        return 1;
    }

    printf("Network Interface: %s\n", device);
    printf("Capturing TCP Packets...\n");
    printf("Press Ctrl+C to stop.\n");

    handle = pcap_open_live(device, 65536, 1, 1000,
                            error_buffer);

    if (handle == NULL) {
        printf("Capture Error: %s\n", error_buffer);
        return 1;
    }

    if (pcap_datalink(handle) != DLT_EN10MB) {
        printf("Ethernet interface required.\n");
        pcap_close(handle);
        return 1;
    }

    struct bpf_program filter;

    if (pcap_compile(handle, &filter, "tcp", 0,
                     PCAP_NETMASK_UNKNOWN) == -1) {
        printf("Filter compilation failed: %s\n",
               pcap_geterr(handle));
        pcap_close(handle);
        return 1;
    }

    if (pcap_setfilter(handle, &filter) == -1) {
        printf("Setting filter failed: %s\n",
               pcap_geterr(handle));
        pcap_freecode(&filter);
        pcap_close(handle);
        return 1;
    }

    pcap_freecode(&filter);

    pcap_loop(handle, 0, packet_handler, NULL);

    pcap_close(handle);
    return 0;
}
