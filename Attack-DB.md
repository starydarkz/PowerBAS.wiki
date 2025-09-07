# PB-T1592.001-01
Enumerate PlugNPlay Camera using powershell commandlet. this technique was seen in dcrat malware backdoor capabilities where it enumerate the camera info mounted on the compromised host. reference: https://www.mandiant.com/resources/analyzing-dark-crystal-rat-backdoor
- Attack Name: Enumerate PlugNPlay Camera.

- ID Mitre: T1592.001
- Tags: powershell, discovery_info
- References: https://github.com/redcanaryco/atomic-red-team/blob/master/atomics/T1592.001/T1592.001.md#atomic-test-1---enumerate-plugnplay-camera


**Steps Requirements:**

```N/A```

**Steps Commands:**



_Step 1_

``` powershell
Get-CimInstance -Query "SELECT * FROM Win32_PnPEntity WHERE (PNPClass = 'Image' OR PNPClass = 'Camera')"
```
**Steps Cleanup**

```
N/A
```

# PB-T1007-01

- Attack Name: Enumerate System Services
- ID Mitre: T1592.001
- Tags: powershell, discovery_info
- Create from: https://github.com/redcanaryco/atomic-red-team/blob/master/atomics/T1592.001/T1592.001.md#atomic-test-1---enumerate-plugnplay-camera


**Steps Requirements:**

```N/A```

**Steps Commands:**

_Step 1_

``` batch
net start
```

**Steps Cleanup**

```
N/A
```
***
