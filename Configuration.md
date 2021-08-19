### Configuration Files

#### Log Configuration
* **log_dir** identifies the location where event and error logs is stored.
* **date_format** identifies the date format that the program will use. This must contain day, month & year and affects all date formatting.
* **time_format** identifies the time format that the program will use. This must contain hour, minute & second and affects all time formatting.

#### Network Monitor Configuration
* **interface_id** identifies the target network interface for traffic monitoring.

    ### How to get your Interface Device ID 

    #### Windows
    - Open the command prompt
    - Run "getmac" command without quotes
    - Refer to the output. Your device ID will be shown under Transport Name, ***inside the curly braces***.

    | Physical Address  | Transport Name                                            |
    |-------------------|-----------------------------------------------------------|
    | FF-A1-A2-A3-A4-A5 | \Device\Tcpip_{***ABCDEF12-3456-7890-ABCD-EF123456789***} |

    #### Linux
    - Run "ip addr" command without quotes.
    - On the sample result below, your interface id is 'enp0s3'. 

    **enp0s3**: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000\
    link/ether 08:00:27:19:ac:a0 brd ff:ff:ff:ff:ff:ff\
    inet 192.168.254.119/24 brd 192.168.254.255 scope global dynamic enp0s3

* **ip_address** identifies the exact IP address to listen to, from the chosen network interface.

    ### How to get your IP Address

    #### Windows
    - Open the command prompt
    - Run "ipconfig" command without quotes
    - Refer to the output. Your IP address will be shown under "IPv4 Address" of your target interface

    IPv4 Address. . . . . . . . . . . : **192.168.69.69**

    #### Linux
    - Run "ip addr" command without quotes.
    - On the sample result below, your IP address is '192.168.254.119'.

    enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000\
    link/ether 08:00:27:19:ac:a0 brd ff:ff:ff:ff:ff:ff\
    inet **192.168.254.119**/24 brd 192.168.254.255 scope global dynamic enp0s3

#### Home Call Configuration
These configs are inactive and will be used future in releases.
* **check_update** indicates whether the program would check for updated packages online.
* **update_interval** identifies the amount of time in minutes, on when the program will check for updates. 
* **send_intel** indicates whether the program will anonymously send public IPs detected by The Dupe for threat intelligence.
* **send_interval** identifies the amount of time in minutes, on when the program send intel to the honeynet.

#### Service Monitoring Configuration
* **monitor** accepts one service to monitor per line. For multiple services, add monitor keyword every entry then its value.
Monitor keyword accepts the format [protocol]<space>[Port Number]<space>[Port Name] as value,
_eg.: monitor=TCP 20 FTP._

#### Whitelist Configuration
* **"whitelist** accepts one service and IP pair to monitor per line. For multiple pairs, add whitelist keyword every entry then its value. Whitelist keyword accepts the format [Source IP]<space>[protocol]<space>[Port Number]<space>[Port Name] as value, _eg.: "whitelist=10.0.0.1 UDP 123"_

[<< Home](https://github.com/BV5Tl0N/TheDupe/wiki)