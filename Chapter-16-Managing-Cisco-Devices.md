#Components

| Component | Description | 
| --- | --- |
| Bootstrap | Boot router, load IOS | 
| POST | Check hardware & identify interfaces | 
| ROM Monitor | manufacturing, testing, troubleshooting | 
| Mini-IOS | RXBOOT, bootloader. load IOS to flash, maintenance | 
| RAM | Holds packet buffers, ARP caches, routing tables, running-config. | 
| ROM | Holds POST, bootstrap & mini IOS | 
| Flash | Stores IOS | 
| NVRAM | Stores config and conf register. | 
| Config register | controls boot sequence. 0x2102 default | 

# Boot sequence
1. POST
2. Boostrap loads IOS
3. Config loaded
4. Use startup-config or Carrier Detect (TFTP) or setup mode

# Configuration register
Bit | Desc
--- | ---
0-3 | Boot field
6 | Ignore NVRAM
7 | OEM bit
8 | Break disabled
10 | IP broadcast with all zeros
5, 11-12 | Console line speed
13 | Boot default ROM if network boot fails
14 | IP broadcasts do not have net numbers
15 | enable diagnostics and ignore NVRAM

* rommon: 0x2100
* Mini-IOS: 0x2101 
* Default (NVRAM): 0x2102
* Password recovery: 0x2142 (doesn't load config)




```
R(config)#config-register 0x2142
R(config)#do sh ver
..
Configuration register is 0x2102 (will be 0x2142 at next reload)
```

# Boot sequence
```
boot system flash c2800nm-advsecurityk9-mz.1551-4.M6.bin
boot system tftp c2800nm-advsecurity9-mz.151-4.M6.bin 1.1.1.2
boot system rom
```

# Recovering passwords
Bit 6! 0x2142

1. CTRL + Break or shift+ctrl+6, b during startup
2. `rommon 1 >confreg 0x2142`
3. `rommon 2 >reset` or `I`
4. say no to setup mode, press enter to go into user mode, enable into privileged mode
5. `copy start run`
6. `r(config)#enable secret okke`
7. `r(config)#config-register 0x2102`
8. `#copy run start`

# Licensing
* UDI: Unique device identifier `sh license udi`
* PID: Product ID
* PAK: Product Authentication Key
* `R#license install flash:FTX420248928025_48205252.lic
* Enable Right-to-Use license `R(config)#license boot module c2900 technology-package securityk9`
* backup `license save flash:Okke_license.lic`

## disable licensing
```
R#license boot module c2900 technology-package securityk9 disable
R#license clear securityk9
R#config t
R(config)#no license boot module c2900 technology-package securityk9 disable
exit
reload
```