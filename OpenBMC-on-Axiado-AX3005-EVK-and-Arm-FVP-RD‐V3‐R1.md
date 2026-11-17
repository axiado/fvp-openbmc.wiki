## Overview
This document outlines steps to reproduce a proof-of-concept using OpenBMC on the Axiado AX3005 EVK and the Arm FVP RD-V3-R1 platform. The goal is to demonstrate IPMI, PLDM/MCTP, and Redfish communication.

- **Reference Platform**: RD-V3-R1
- **BMC**: Axiado AX3005 EVK

### Communication Channels Demonstrated

- IPMI Communication
- PLDM/MCTP Communication (Sensor Reading and CPER Event)
- Redfish Communication
- Host Serial Console

---

## Host Machine Requirements

- **Storage**: 500GB SSD
- **Memory**: 64GB RAM
- **UART**: 3 UART ports required, or use USB-to-TTY adapters to expand available UART interfaces  
- **USB**: 2 USB ports required , one for USB-Net , One for FT232H
  - 1 × USB port for USB Network (USB-Net)
  - 1 × USB port for FT232H
- **Ethernet**: require to access BMC network

---

## Communication Architecture

### Channels

- **In-band (IPMI over Serial)**: Between Application Processors (AP) and BMC
- **Side-band (PLDM/MCTP over Serial)**: Between Management Control Processor (MCP) and BMC
- **Host Serial Console**: Between Application Processors (AP) and BMC

### Block Diagram
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/3f48f707-6124-4490-850f-bcf68b511ba4" />

## Build FVP-OpenBMC
### Requirement 
requires 3 private repos for the AX3005 , please send the request to have the permission via the Axiado contact window
- [caliptra_img_gen](https://github.com/axiado/caliptra_img_gen) to build Caliptra manifest bundle image to provision the 64MB SPI Flash
- [bmc_pb](https://github.com/axiado/bmc_pb) BMC prebuilt binaries
- [crypto](https://github.com/axiado/crypto) crypto tool may be dropped in the future
### Steps
ref: https://github.com/axiado/fvp-openbmc/edit/axiado-ax3005-fvp/meta-axiado-sdk/README.md
or just following the steps
```
git clone https://github.com/axiado/fvp-openbmc.git
cd fvp-openbmc
git checkout axiado-ax3005-fvp
. setup evk-ax3005-fvp-github
bitbake obmc-phosphor-image
```
### Redfish update
```
for the Redfish update
use the pldm fw package `axiado-flash-evk-ax3005-fvp-github.fwpkg` for Redfish update
 
curl -k -u "root:0penBmc" \
     -X POST \
     -F 'UpdateFile=@${PATH_TO_FILE}/${FILE};type=application/octet-stream;filename="${FILE}"' \
     -F 'UpdateParameters={"@Redfish.OperationApplyTime":"Immediate"}' \
     https://${BMC_IP}/redfish/v1/UpdateService/update-multipart
```


## Build ARM FVP

The following steps are referenced from the [ARM FVP PoC README](https://gitlab.arm.com/server_management/PoCs/fvp-poc/-/blob/main/README.md?ref_type=heads#build) and were verified on a clean Ubuntu 22.04 environment.

```
# setup docker
sudo apt-get update
sudo apt-get install docker.io
sudo chmod 666 /var/run/docker.sock
newgrp docker

# add group once up command fail and relogin
sudo usermod -aG docker <user>
docker ps

# setup personal git config
git config --global user.name "<your name>"
git config --global user.email "<yourmail>@axiado.com"

# prepare fvp-poc env
sudo apt install -y gawk diffstat chrpath lz4 pv xterm sshpass socat inotify-tools python-is-python3 retry python3-pip pyftdi
sudo pip3 install pyseria pyftdi

# build fvp-poc
git clone https://gitlab.arm.com/server_management/PoCs/fvp-poc.git
cd fvp-poc/
./build.sh setup
cd host/container-scripts
./container.sh build
cd ../..
./build.sh build bmcfvp
```


---

## IO Configurations
#### Figure 1 - Top view
- **USB-NET**:  PC USB connected Type-A to Type-A (Blue cable) to BMC(J21)
- **USB-GPIO**: FT232H adapter connected to two GPIO signals
- **BMC Eth0**: Ethernet connection to the BMC network (White cable)
- **USB-TTY(x3)**: Serial adapters that support automatic voltage detection for 1.8 V and 3.3 V UART interfaces

<img alt="FVPHost+HV3" src="https://github.com/user-attachments/assets/80832747-4010-4364-8bde-957edd244bb9" />

#### Figure 2 - Pins Zoom in
- **1.8v**: UART0(J7-1,3) , UART1(J7-5,7)  
- **3.3v**: UART2(J7-9,11), GPIO (J82-15,17) 
<img alt="ARM_FVP_HV-3_ZoomIn" src="https://github.com/user-attachments/assets/b1338730-7259-43cf-a79c-fed6def38f68" />


### UART Device Mapping
<img width="2000" height="300" alt="image" src="https://github.com/user-attachments/assets/babcd70a-746c-431c-83af-569c71499f6d" />

> **Note 1**: We use udev rule combine with "idVendor", "idProduct", and "serial" to map /dev/ttyUSBX device node to /dev/console_[ipmi_over_uart | mctp_over_uart | sol] respectively.

```
Add "/etc/udev/rules.d/99-console-core.rules"

SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="ABASMQNB", SYMLINK+="console_ipmi_over_uart"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="ABASJVE3", SYMLINK+="console_mctp_over_uart"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="ABASN39G", SYMLINK+="console_sol"

sudo udevadm control --reload-rules
sudo udevadm trigger
```


---

## GPIO Power Control

Using the FT232H breakout as a USB-to-GPIO dongle allows run.sh on the host machine to monitor GPIO requests, launch or shut down the FVP model, and report power status. Please refer to the header pinout below for the connection between the Axiado AX3005 and the FT232H breakout, and connect the FT232H breakout to the host machine.

### GPIO Header Setting
| Function       | Axiado AX3005 Pins | FT232H Pins |
|----------------|--------------------|-------------|
| Power Request  | J82, Pin 15 (3.3v) | AD0         |
| Power Good     | J82, Pin 17 (3.3v) | AD1         |
| Ground         | J82, Pin 29 (GND)  | GND         |

---

## PoC Network Setup

This proof-of-concept utilizes TUN/TAP virtual network devices. You need to install additional packages on the host machine and configure TAP interface before running the demo.

This command installs additional packages on the host machine, the user is expected to have sufficient privileges to run the command on the host machine. See details in https://neoverse-reference-design.docs.arm.com/en/latest/user_guides/getting_started.html?highlight=tap#enable-network-for-fvp-s-optional

```bash
# confirm detected USB Network
$> lsusb -d 1d6b:0103

# Host Dependencies
$> sudo apt update
$> sudo apt install qemu-kvm libvirt-daemon-system iproute2

# Ensure that libvirtd service is running
$> sudo systemctl start libvirtd

# the host NIC might be different
# you can confirm the interface name by running
#$> ip -o link | grep -i '72:45:77:aa:f7:89' | awk -F': ' '{print $2}' | awk '{print $1}'
# since we have fixed the mac address, the interface name should remain the same between reboots

$> NIC=enx724577aaf789
$> BR=virbr0
$> TAP=tap0

# Example uses `virbr0` for the bridge name
$> sudo ip link add name "$BR" type bridge
$> sudo ip link set dev "$BR" up

# Use `ip addr show "$BR" to verify if the
# virbr0 interface has 192.168.122.1 as its IP address
# if not set using `ip addr add 192.168.122.1/24 dev "$BR"`

# Create tap for the VM and add it to the bridg
$> sudo ip tuntap add dev "$TAP" mode tap user $(whoami)
$> sudo ip link set "$TAP" promisc on
$> sudo ip addr add 0.0.0.0 dev "$TAP"
$> sudo ip link set "$TAP" up
$> sudo ip link set "$TAP" master "$BR"

# Attach the usb NIC to the bridge
$> sudo ip link set dev "$NIC" master "$BR"

# Verify bridge and link status
$> ip addr show "$BR"
$> bridge link

# 
```

---

## Connect Axiado AX3005 EVK and FVP RDV3R1

### Auto-run Script

```
./run.sh -m ${FVP_MODEL_PATH} -ast -bmc_ip ${BMC_IP} -uart_to_ap console_ipmi_over_uart -uart_to_mcp console_mctp_over_uart -uart_to_sol console_sol
```

Sample command:
```
./run.sh -m ~/fvp/FVP_RD_V3_R1/models/Linux64_GCC-9.3/FVP_RD_V3_R1 -ast -bmc_ip 10.106.0.113 -uart_to_ap console_ipmi_over_uart -uart_to_mcp console_mctp_over_uart -uart_to_sol console_sol
```

---

## Test

### SSH Login
SSH login to OpenBMC with credentials:

- **Username**: `root`
- **Password**: `0penBmc`
> **Note**: The key point is that the "O" in Open is actually the digit zero "0". Also, one may want to type "BMC" for the second part, but only the "B" is capitalized.
```
ssh root@${BMC_IP}
root@10.106.0.115's password:
root@evk-ax3005-fvp:~#
```

---

### Redfish APIs
Query Redfish APIs
```
curl -k -u root:0penBmc -X GET https://${BMC_IP}/redfish/v1
```

Example response:
```json
{
  "@odata.id": "/redfish/v1",
  "@odata.type": "#ServiceRoot.v1_15_0.ServiceRoot",
  "AccountService": {
    "@odata.id": "/redfish/v1/AccountService"
  },
  "Cables": {
    "@odata.id": "/redfish/v1/Cables"
  },
  "CertificateService": {
    "@odata.id": "/redfish/v1/CertificateService"
  },
  "Chassis": {
    "@odata.id": "/redfish/v1/Chassis"
  },
  "EventService": {
    "@odata.id": "/redfish/v1/EventService"
  },
  "Fabrics": {
    "@odata.id": "/redfish/v1/Fabrics"
  },
  "Id": "RootService",
  "JsonSchemas": {
    "@odata.id": "/redfish/v1/JsonSchemas"
  },
  "Links": {
    "ManagerProvidingService": {
      "@odata.id": "/redfish/v1/Managers/bmc"
    },
    "Sessions": {
      "@odata.id": "/redfish/v1/SessionService/Sessions"
    }
  },
  "Managers": {
    "@odata.id": "/redfish/v1/Managers"
  },
  "Name": "Root Service",
  "ProtocolFeaturesSupported": {
    "DeepOperations": {
      "DeepPATCH": false,
      "DeepPOST": false
    },
    "ExcerptQuery": false,
    "ExpandQuery": {
      "ExpandAll": false,
      "Levels": false,
      "Links": false,
      "NoLinks": false
    },
    "FilterQuery": false,
    "OnlyMemberQuery": true,
    "SelectQuery": true
  },
  "RedfishVersion": "1.17.0",
  "Registries": {
    "@odata.id": "/redfish/v1/Registries"
  },
  "SessionService": {
    "@odata.id": "/redfish/v1/SessionService"
  },
  "Systems": {
    "@odata.id": "/redfish/v1/Systems"
  },
  "Tasks": {
    "@odata.id": "/redfish/v1/TaskService"
  },
  "TelemetryService": {
    "@odata.id": "/redfish/v1/TelemetryService"
  },
  "UUID": "317ce655-91d1-4c82-89db-6178367d6a09",
  "UpdateService": {
    "@odata.id": "/redfish/v1/UpdateService"
  }
}
```
---

### ipmitool

ipmitool out-of-band to OpenBMC with credentials - `root:0penBmc`

```
ipmitool -I lanplus -C 17 -N 3 -p 623 -U root -P 0penBmc -H 10.106.0.115 power status
Chassis Power is on
```
#### sol
```
ipmitool -I lanplus -C 17 -N 3 -p 623 -U root -P 0penBmc -H 10.106.0.115 sol activate
[SOL Session operational.  Use ~? for help]
```
---

### FVP RD-V3-R1

###### IPMI Commandline Application on UEFI Shell

To enter the UEFI shell, below is a sample IPMI command executed in the UEFI shell.
```
Shell> ipmiutil -r 0x6 0x46 0x1
72 6F 6F 74 00 00 00 00 00 00 00 00 00 00 00 00 E1
Shell>
```

###### Ipmitool Application on OS

```
# ipmitool -I serial-basic -D /dev/ttyAMA2 raw 0x6 0x1
 00 00 00 00 02 00 00 00 00 00 00 00 00 00 00
#
```


### PLDM Functionality
```
busctl tree xyz.openbmc_project.PLDM
```

Example output:
```
`- /xyz
  `- /xyz/openbmc_project
    |- /xyz/openbmc_project/control
    | `- /xyz/openbmc_project/control/system
    |   `- /xyz/openbmc_project/control/system/ProcessorModule_Effecter_1
    |- /xyz/openbmc_project/inventory
    | `- /xyz/openbmc_project/inventory/system
    |   `- /xyz/openbmc_project/inventory/system/board
    |     `- /xyz/openbmc_project/inventory/system/board/ProcessorModule
    |       |- /xyz/openbmc_project/inventory/system/board/ProcessorModule/ProcessorModule_CoreTemp
    |       |- /xyz/openbmc_project/inventory/system/board/ProcessorModule/ProcessorModule_CrashDumpFileSize
    |       `- /xyz/openbmc_project/inventory/system/board/ProcessorModule/ProcessorModule_TelemetryFileSize
    |- /xyz/openbmc_project/metric
    |- /xyz/openbmc_project/pldm
    | `- /xyz/openbmc_project/pldm/file
    |   `- /xyz/openbmc_project/pldm/file/ProcessorModule
    |     |- /xyz/openbmc_project/pldm/file/ProcessorModule/CrashDump0
    |     `- /xyz/openbmc_project/pldm/file/ProcessorModule/TelemetryData
    |- /xyz/openbmc_project/sensors
    | |- /xyz/openbmc_project/sensors/byte
    | | |- /xyz/openbmc_project/sensors/byte/ProcessorModule_CrashDumpFileSize
    | | `- /xyz/openbmc_project/sensors/byte/ProcessorModule_TelemetryFileSize
    | `- /xyz/openbmc_project/sensors/temperature
    |   `- /xyz/openbmc_project/sensors/temperature/ProcessorModule_CoreTemp
    `- /xyz/openbmc_project/software
      |- /xyz/openbmc_project/software/PLDM_Device_Firmware_Device_10_Component_100_9598
      `- /xyz/openbmc_project/software/pldm
```


### PLDM Sensor Reading
```bash
curl -k -u root:0penBmc -X GET https://10.106.0.115/redfish/v1/Chassis/ProcessorModule/Sensors/temperature_ProcessorModule_CoreTemp
```

Example response:
```json
{
  "@odata.id": "/redfish/v1/Chassis/ProcessorModule/Sensors/temperature_ProcessorModule_CoreTemp",
  "@odata.type": "#Sensor.v1_11_1.Sensor",
  "Id": "temperature_ProcessorModule_CoreTemp",
  "Name": "ProcessorModule CoreTemp",
  "Reading": 31.0,
  "ReadingRangeMax": 255.0,
  "ReadingRangeMin": 0.0,
  "ReadingType": "Temperature",
  "ReadingUnits": "Cel",
  "Status": {
    "Health": "OK",
    "State": "Enabled"
  },
  "Thresholds": {
    "LowerCaution": {
      "Reading": 5.0
    },
    "LowerCritical": {
      "Reading": 0.0
    },
    "LowerFatal": {
      "Reading": 0.0
    },
    "UpperCaution": {
      "Reading": 90.0
    },
    "UpperCritical": {
      "Reading": 100.0
    },
    "UpperFatal": {
      "Reading": 0.0
    }
  }
}
```

### PLDM CPER Event

A sample RAS error CPER record can be sent from the MCP firmware to the BMC.

To do this, execute the command below in the MCP terminal window `terminal_uart_mcp` that repeatedly prints the PLDM/MCTP logs.

> **Note**: To enter MCP Debug Prompt, press `Ctrl+e` on MCP debug console. To exit MCP Debug Prompt, press `Ctrl+d` on MCP debug console.

```
[CLI_DEBUGGER_MODULE] Entering CLI
> pldm cper
[PLDM FW] Send Platform Event Message - CPER ...
>
```

To retrieve the CPER event information and download CPER event logs with Redfish APIs, use the following Redfish command:

```bash
curl -k -u root:0penBmc -X GET https://${BMC_IP}/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1
```

Example response:
```json
{
  "@odata.id": "/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1",
  "@odata.type": "#LogEntry.v1_11_0.LogEntry",
  "AdditionalDataSizeBytes": 232,
  "AdditionalDataURI": "/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1/attachment",
  "Created": "2026-08-21T07:40:17.943395+00:00",
  "DiagnosticDataType": "CPER",
  "EntryType": "Event",
  "Id": "1",
  "Name": "FaultLog Dump Entry"
}
```

Download and decode the CPER data:

```bash
curl -k -u root:0penBmc -X GET https://${BMC_IP}/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1/attachment | base64 -d | hexdump -C
```

Example output:
```
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   312  100   312    0     0   5172      0 --:--:-- --:--:-- --:--:--  5200
00000000  43 50 45 52 00 00 ff ff  ff ff 01 00 02 00 00 00  |CPER............|
00000010  03 00 00 00 e8 00 00 00  15 1e 10 00 19 07 25 20  |..............% |
00000020  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000050  96 2f 29 4e 43 d8 55 4a  a8 c2 d4 81 f2 7e be ee  |./)NC.UJ.....~..|
00000060  67 45 8b 6b 00 00 00 00  04 00 00 00 00 00 00 00  |gE.k............|
00000070  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000080  c8 00 00 00 20 00 00 00  2c 20 03 00 53 00 00 00  |.... ..., ..S...|
00000090  96 2a 21 81 ed 09 96 49  94 71 8d 72 9c 8e 69 ed  |.*!....I.q.r..i.|
000000a0  48 cc 6b d5 1d 0f 94 18  9b 87 56 29 1f 79 62 ad  |H.k.......V).yb.|
000000b0  01 00 00 00 41 72 6d 20  4d 43 50 20 46 69 72 6d  |....Arm MCP Firm|
000000c0  77 61 72 65 00 00 00 00  02 02 00 00 00 00 00 00  |ware............|
000000d0  00 00 00 00 00 00 00 00  61 d2 21 c1 16 1f 83 45  |........a.!....E|
000000e0  88 48 e8 89 d9 03 bd 19                           |.H......|
000000e8
```

Use Linux command line applications cper-convert, built from the [libcper](https://github.com/openbmc/libcper) to convert CPER event logs into JSON format.
```
curl -k -u root:0penBmc -X GET https://${BMC_IP}/redfish/v1/Managers/bmc/LogServices/FaultLog/Entries/1/attachment |base64 -d > cper_debug.dump
./cper-convert to-json cper_debug.dump
{
  "header":{
    "revision":{
      "major":0,
      "minor":0
    },
    "sectionCount":1,
    "severity":{
      "code":2,
      "name":"Corrected"
    },
    "recordLength":232,
    "timestamp":"2025-07-19T10:24:15+00:00",
    "timestampIsPrecise":false,
    "platformID":"00000000-0000-0000-0000-000000000000",
    "creatorID":"00000000-0000-0000-0000-000000000000",
    "notificationType":{
      "guid":"4e292f96-d843-4a55-a8c2-d481f27ebeee",
      "type":"CPE"
    },
    "recordID":1804289383,
    "flags":{
      "value":4,
      "name":"HW_ERROR_FLAGS_SIMULATED"
    },
    "persistenceInfo":0
  },
  "sectionDescriptors":[
    {
      "sectionOffset":200,
      "sectionLength":32,
      "revision":{
        "major":32,
        "minor":44
      },
      "flags":{
        "primary":true,
        "containmentWarning":true,
        "reset":false,
        "errorThresholdExceeded":false,
        "resourceNotAccessible":true,
        "latentError":false,
        "propagated":true,
        "overflow":false
      },
      "sectionType":{
        "data":"81212a96-09ed-4996-9471-8d729c8e69ed",
        "type":"Firmware Error Record Reference"
      },
      "fruID":"d56bcc48-0f1d-1894-9b87-56291f7962ad",
      "fruText":"Arm MCP Firmware",
      "severity":{
        "code":1,
        "name":"Fatal"
      }
    }
  ],
  "sections":[
    {
      "message":"A Firmware Error occurred",
      "Firmware":{
        "errorRecordType":{
          "value":2,
          "name":"SOC Firmware Error Record (Type2)"
        },
        "revision":2,
        "recordID":0,
        "recordIDGUID":"c121d261-1f16-4583-8848-e889d903bd19"
      }
    }
  ]
}
```

## Reference
https://gitlab.arm.com/server_management/PoCs/fvp-poc/-/blob/main/docs/ast2600evk_fvphost/README.md?ref_type=heads&plain=1
```