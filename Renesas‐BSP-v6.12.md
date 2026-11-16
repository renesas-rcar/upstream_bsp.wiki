# Version: Renesas-BSP v6.12.115

**Board: Ironhide (R-Car X5H v1.0)**

<table>
<tr>
<td>

**No.**
</td>
<td>

**Modules**
</td>
<td>

**Result**
</td>
</tr>
<tr>
<td>1</td>
<td>Audio</td>
<td>OK</td>
</tr>
<tr>
<td>2</td>
<td>CAN-FD</td>
<td>OK</td>
</tr>
<tr>
<td>3</td>
<td>CAN-XL</td>
<td>NG</td>
</tr>
<tr>
<td>4</td>
<td>CMEM driver</td>
<td>OK</td>
</tr>
<tr>
<td>5</td>
<td>CPU Frequency driver</td>
<td>NT</td>
</tr>
<tr>
<td>6</td>
<td>Display driver</td>
<td>OK</td>
</tr>
<tr>
<td>7</td>
<td>DMAC</td>
<td>OK</td>
</tr>
<tr>
<td>8</td>
<td>Ethernet Switch3 1G/10G & Ethernet-TSN(ES)</td>
<td>OK</td>
</tr>
<tr>
<td>9</td>
<td>GPIO</td>
<td>OK</td>
</tr>
<tr>
<td>10</td>
<td>gPTP driver</td>
<td>OK</td>
</tr>
<tr>
<td>11</td>
<td>I2C</td>
<td>OK</td>
</tr>
<tr>
<td>12</td>
<td>I3C</td>
<td>NG</td>
</tr>
<tr>
<td>13</td>
<td>MFIS Lock driver</td>
<td>OK</td>
</tr>
<tr>
<td>14</td>
<td>MMC</td>
<td>OK</td>
</tr>
<tr>
<td>15</td>
<td>MP-PHY</td>
<td>OK</td>
</tr>
<tr>
<td>16</td>
<td>MSIOF driver</td>
<td>OK</td>
</tr>
<tr>
<td>17</td>
<td>PCIe4</td>
<td>OK</td>
</tr>
<tr>
<td>18</td>
<td>PCIe6</td>
<td>NT</td>
</tr>
<tr>
<td>19</td>
<td>PWM/TPU</td>
<td>OK</td>
</tr>
<tr>
<td>20</td>
<td>RPC (HyperFlash)</td>
<td>OK</td>
</tr>
<tr>
<td>21</td>
<td>RPMsg driver</td>
<td>OK</td>
</tr>
<tr>
<td>22</td>
<td>RTC driver</td>
<td>NG</td>
</tr>
<tr>
<td>23</td>
<td>RWDT</td>
<td>OK</td>
</tr>
<tr>
<td>24</td>
<td>SCIF/HSCIF</td>
<td>OK</td>
</tr>
<tr>
<td>25</td>
<td>SMMU</td>
<td>NG</td>
</tr>
<tr>
<td>26</td>
<td>Thermal</td>
<td>OK</td>
</tr>
<tr>
<td>27</td>
<td>Timer driver</td>
<td>OK</td>
</tr>
<tr>
<td>28</td>
<td>UFS</td>
<td>OK</td>
</tr>
<tr>
<td>29</td>
<td>UIO driver</td>
<td>OK</td>
</tr>
<tr>
<td>30</td>
<td>USB driver</td>
<td>OK</td>
</tr>
<tr>
<td>31</td>
<td>Video Capture driver</td>
<td>NT</td>
</tr>
<tr>
<td>32</td>
<td>VSPM</td>
<td>OK</td>
</tr>
<tr>
<td>33</td>
<td>WCRC</td>
<td>OK</td>
</tr>
<tr>
<td>34</td>
<td>WWDT</td>
<td>OK</td>
</tr>
</table>

Total/OK/NG/NT - 34/27/4/3

**Note:**

* CMEM, Display, VSPM use out-tree drivers, Image must be built by Yocto Project
* Display: Resolution 1920x1080i not verified due to lack of test device.
* MP-PHY: This module is covered by module USB
* 3 NT cases relating to:
  * PCIe6, Video Capture driver: Lack of test device, test results will be appended later
  * CPU Frequency driver: Due to limitation in Linux-SCP communication, this driver is not supported

**Issues:**

<table>
<tr>
<td>

**Module**
</td>
<td>

**Issue**
</td>
</tr>
<tr>
<td>I3C</td>
<td>The error log appears when adding I3C device</td>
</tr>
<tr>
<td>RTC</td>
<td>The time from this driver is not accurate</td>
</tr>
<tr>
<td>SMMU</td>
<td>When testing iperf3 on RSWITCH3, the Transfer and Bitrate drop to 0</td>
</tr>
<tr>
<td>BOOT</td>
<td>The X5H Ironhide board fails to boot the kernel if maxcpus is set greater than or equal to 8</td>
</tr>
<tr>
<td>CAN-XL</td>
<td>CAN-XL: Failed to send data with dbitrate equal to or greater than 5Mbps</td>
</tr>
</table>

---

# Version: Renesas-BSP v6.12.110

**Board: Ironhide (R-Car X5H v1.0)**

<table>
<tr>
<td>

**No.**
</td>
<td>

**Modules**
</td>
<td>

**Result**
</td>
</tr>
<tr>
<td>1</td>
<td>Audio</td>
<td>OK</td>
</tr>
<tr>
<td>2</td>
<td>CAN-FD</td>
<td>OK</td>
</tr>
<tr>
<td>3</td>
<td>CANXL</td>
<td>OK</td>
</tr>
<tr>
<td>4</td>
<td>CMEM driver</td>
<td>OK</td>
</tr>
<tr>
<td>5</td>
<td>CPU Frequency driver</td>
<td>NT</td>
</tr>
<tr>
<td>6</td>
<td>Display driver</td>
<td>OK</td>
</tr>
<tr>
<td>7</td>
<td>DMAC</td>
<td>OK</td>
</tr>
<tr>
<td>8</td>
<td>Ethernet Switch3 1G/10G & Ethernet-TSN(ES)</td>
<td>OK</td>
</tr>
<tr>
<td>9</td>
<td>GPIO</td>
<td>OK</td>
</tr>
<tr>
<td>10</td>
<td>gPTP driver</td>
<td>OK</td>
</tr>
<tr>
<td>11</td>
<td>I2C</td>
<td>OK</td>
</tr>
<tr>
<td>12</td>
<td>I3C</td>
<td>NG</td>
</tr>
<tr>
<td>13</td>
<td>MFIS Lock driver</td>
<td>OK</td>
</tr>
<tr>
<td>14</td>
<td>MMC</td>
<td>OK</td>
</tr>
<tr>
<td>15</td>
<td>MP-PHY</td>
<td>OK</td>
</tr>
<tr>
<td>16</td>
<td>MSIOF driver</td>
<td>OK</td>
</tr>
<tr>
<td>17</td>
<td>PCIe4</td>
<td>OK</td>
</tr>
<tr>
<td>18</td>
<td>PCIe6</td>
<td>NT</td>
</tr>
<tr>
<td>19</td>
<td>PWM/TPU</td>
<td>OK</td>
</tr>
<tr>
<td>20</td>
<td>RPC (HyperFlash)</td>
<td>OK</td>
</tr>
<tr>
<td>21</td>
<td>RPMsg driver</td>
<td>OK</td>
</tr>
<tr>
<td>22</td>
<td>RTC driver</td>
<td>NG</td>
</tr>
<tr>
<td>23</td>
<td>RWDT</td>
<td>OK</td>
</tr>
<tr>
<td>24</td>
<td>SCIF/HSCIF</td>
<td>OK</td>
</tr>
<tr>
<td>25</td>
<td>SMMU</td>
<td>NG</td>
</tr>
<tr>
<td>26</td>
<td>Thermal</td>
<td>OK</td>
</tr>
<tr>
<td>27</td>
<td>Timer driver</td>
<td>OK</td>
</tr>
<tr>
<td>28</td>
<td>UFS</td>
<td>OK</td>
</tr>
<tr>
<td>29</td>
<td>UIO driver</td>
<td>OK</td>
</tr>
<tr>
<td>30</td>
<td>USB driver</td>
<td>OK</td>
</tr>
<tr>
<td>31</td>
<td>Video Capture driver</td>
<td>NT</td>
</tr>
<tr>
<td>32</td>
<td>VSPM</td>
<td>OK</td>
</tr>
<tr>
<td>33</td>
<td>WCRC</td>
<td>OK</td>
</tr>
<tr>
<td>34</td>
<td>WWDT</td>
<td>OK</td>
</tr>
</table>

Total/OK/NG/NT - 34/28/3/3

**Note:**

* CMEM, Display, VSPM are out-tree drivers, Image must be built by Yocto Project
* MP-PHY: This module is covered by module USB
* 3 NT cases relating to:
  * PCIe6, Video Capture driver: Lack of test device, test results will be appended later
  * CPU Frequency driver: Due to limitation in Linux-SCP communication, this driver is not supported

**Issues:**

<table>
<tr>
<td>

**Module**
</td>
<td>

**Issue**
</td>
</tr>
<tr>
<td>I3C</td>
<td>The error log appears when adding I3C device</td>
</tr>
<tr>
<td>RTC</td>
<td>The time from this driver is not accurate</td>
</tr>
<tr>
<td>SMMU</td>
<td>When testing iperf3 on RSWITCH3, the Transfer and Bitrate drop to 0</td>
</tr>
<tr>
<td>BOOT</td>
<td>The X5H Ironhide board fails to boot the kernel if maxcpus is set greater than or equal to 8</td>
</tr>
</table>

---

# Version: Renesas-BSP v6.12.105

**Board: Ironhide (R-Car X5H v1.0)**

<table>
<tr>
<td>

**No.**
</td>
<td>

**Modules**
</td>
<td>

**Result**
</td>
</tr>
<tr>
<td>1</td>
<td>Audio</td>
<td>OK</td>
</tr>
<tr>
<td>2</td>
<td>CAN-FD</td>
<td>OK</td>
</tr>
<tr>
<td>3</td>
<td>CANXL</td>
<td>OK</td>
</tr>
<tr>
<td>4</td>
<td>CMEM driver</td>
<td>OK</td>
</tr>
<tr>
<td>5</td>
<td>CPU Frequency driver</td>
<td>NT</td>
</tr>
<tr>
<td>6</td>
<td>Display driver</td>
<td>OK</td>
</tr>
<tr>
<td>7</td>
<td>DMAC</td>
<td>OK</td>
</tr>
<tr>
<td>8</td>
<td>Ethernet Switch3 1G/10G & Ethernet-TSN(ES)</td>
<td>OK</td>
</tr>
<tr>
<td>9</td>
<td>GPIO</td>
<td>OK</td>
</tr>
<tr>
<td>10</td>
<td>gPTP driver</td>
<td>OK</td>
</tr>
<tr>
<td>11</td>
<td>I2C</td>
<td>OK</td>
</tr>
<tr>
<td>12</td>
<td>I3C</td>
<td>NG</td>
</tr>
<tr>
<td>13</td>
<td>MFIS Lock driver</td>
<td>OK</td>
</tr>
<tr>
<td>14</td>
<td>MMC</td>
<td>OK</td>
</tr>
<tr>
<td>15</td>
<td>MP-PHY</td>
<td>OK</td>
</tr>
<tr>
<td>16</td>
<td>MSIOF driver</td>
<td>OK</td>
</tr>
<tr>
<td>17</td>
<td>PCIe4</td>
<td>OK</td>
</tr>
<tr>
<td>18</td>
<td>PCIe6</td>
<td>NT</td>
</tr>
<tr>
<td>19</td>
<td>PWM/TPU</td>
<td>OK</td>
</tr>
<tr>
<td>20</td>
<td>RPC (HyperFlash)</td>
<td>OK</td>
</tr>
<tr>
<td>21</td>
<td>RPMsg driver</td>
<td>OK</td>
</tr>
<tr>
<td>22</td>
<td>RTC driver</td>
<td>NG</td>
</tr>
<tr>
<td>23</td>
<td>RWDT</td>
<td>OK</td>
</tr>
<tr>
<td>24</td>
<td>SCIF/HSCIF</td>
<td>NT</td>
</tr>
<tr>
<td>25</td>
<td>SMMU</td>
<td>NG</td>
</tr>
<tr>
<td>26</td>
<td>Thermal</td>
<td>OK</td>
</tr>
<tr>
<td>27</td>
<td>Timer driver</td>
<td>OK</td>
</tr>
<tr>
<td>28</td>
<td>UFS</td>
<td>OK</td>
</tr>
<tr>
<td>29</td>
<td>UIO driver</td>
<td>OK</td>
</tr>
<tr>
<td>30</td>
<td>USB driver</td>
<td>OK</td>
</tr>
<tr>
<td>31</td>
<td>Video Capture driver</td>
<td>NT</td>
</tr>
<tr>
<td>32</td>
<td>VSPM</td>
<td>OK</td>
</tr>
<tr>
<td>33</td>
<td>WCRC</td>
<td>OK</td>
</tr>
<tr>
<td>34</td>
<td>WWDT</td>
<td>OK</td>
</tr>
</table>

Total/OK/NG/NT - 34/27/3/4

**Note:**

* CMEM, Display, VSPM are out-tree drivers, Image must be built by Yocto Project
* MP-PHY: This module is covered by module USB
* 4 NT cases relating to:
  * PCIe6, Video Capture driver: Lack of test device, test results will be appended later
  * CPU Frequency driver: Due to limitation in Linux-SCP communication, this driver is not supported
  * SCIF/HSCIF: No test specification, test results will be appended later

**Issues:**

<table>
<tr>
<td>

**Module**
</td>
<td>

**Issue**
</td>
</tr>
<tr>
<td>RTC</td>
<td>The time from this driver is not accurate</td>
</tr>
<tr>
<td>SMMU</td>
<td>When testing iperf3 on RSWITCH3, the Transfer and Bitrate drop to 0</td>
</tr>
<tr>
<td>I3C</td>
<td>The error log appears when adding I3C device</td>
</tr>
</table>

---

# **Version: Renesas-BSP v6.12.100**

**Board: Ironhide (R-Car X5H v1.0)**

<table>
<tr>
<td>

**No.**
</td>
<td>

**Modules**
</td>
<td>

**Result**
</td>
</tr>
<tr>
<td>1</td>
<td>Audio</td>
<td>NT</td>
</tr>
<tr>
<td>2</td>
<td>CAN-FD</td>
<td>OK</td>
</tr>
<tr>
<td>3</td>
<td>CANXL</td>
<td>OK</td>
</tr>
<tr>
<td>4</td>
<td>CMEM driver</td>
<td>OK</td>
</tr>
<tr>
<td>5</td>
<td>CPU Frequency driver</td>
<td>NT</td>
</tr>
<tr>
<td>6</td>
<td>Display driver</td>
<td>OK</td>
</tr>
<tr>
<td>7</td>
<td>DMAC</td>
<td>OK</td>
</tr>
<tr>
<td>8</td>
<td>Ethernet Switch3 1G/10G & Ethernet-TSN(ES)</td>
<td>OK</td>
</tr>
<tr>
<td>9</td>
<td>GPIO</td>
<td>OK</td>
</tr>
<tr>
<td>10</td>
<td>gPTP driver</td>
<td>OK</td>
</tr>
<tr>
<td>11</td>
<td>I2C</td>
<td>OK</td>
</tr>
<tr>
<td>12</td>
<td>I3C</td>
<td>NT</td>
</tr>
<tr>
<td>13</td>
<td>MFIS Lock driver</td>
<td>OK</td>
</tr>
<tr>
<td>14</td>
<td>MMC</td>
<td>OK</td>
</tr>
<tr>
<td>15</td>
<td>MP-PHY</td>
<td>NT</td>
</tr>
<tr>
<td>16</td>
<td>MSIOF driver</td>
<td>OK</td>
</tr>
<tr>
<td>17</td>
<td>PCIe4</td>
<td>OK</td>
</tr>
<tr>
<td>18</td>
<td>PCIe6</td>
<td>NT</td>
</tr>
<tr>
<td>19</td>
<td>PWM/TPU</td>
<td>OK</td>
</tr>
<tr>
<td>20</td>
<td>RPC (HyperFlash)</td>
<td>OK</td>
</tr>
<tr>
<td>21</td>
<td>RPMsg driver</td>
<td>OK</td>
</tr>
<tr>
<td>22</td>
<td>RTC driver</td>
<td>NG</td>
</tr>
<tr>
<td>23</td>
<td>RWDT</td>
<td>OK</td>
</tr>
<tr>
<td>24</td>
<td>SCIF/HSCIF</td>
<td>NT</td>
</tr>
<tr>
<td>25</td>
<td>SMMU</td>
<td>NG</td>
</tr>
<tr>
<td>26</td>
<td>Thermal</td>
<td>OK</td>
</tr>
<tr>
<td>27</td>
<td>Timer driver</td>
<td>OK</td>
</tr>
<tr>
<td>28</td>
<td>UFS</td>
<td>OK</td>
</tr>
<tr>
<td>29</td>
<td>UIO driver</td>
<td>OK</td>
</tr>
<tr>
<td>30</td>
<td>USB driver</td>
<td>OK</td>
</tr>
<tr>
<td>31</td>
<td>Video Capture driver</td>
<td>NT</td>
</tr>
<tr>
<td>32</td>
<td>VSPM</td>
<td>OK</td>
</tr>
<tr>
<td>33</td>
<td>WCRC</td>
<td>OK</td>
</tr>
<tr>
<td>34</td>
<td>WWDT</td>
<td>OK</td>
</tr>
</table>

Total/OK/NG/NT - 34/25/2/7

**Note:**

* CMEM, Display, VSPM are out-tree drivers, Image must be built by Yocto Project
* 7 NT cases relating to:
  * Audio, I3C, PCIe6, Video Capture driver: Lack of test device, test results will be appended later
  * CPU Frequency driver: Due to limitation in Linux-SCP communication, this driver is not supported
  * MP-PHY: This module is covered by module USB
  * SCIF/HSCIF: No test specification, test results will be appended later
* 2 NG cases relating to:
  * RTC: The time from this driver is not accurate
  * SMMU: When testing iperf3 on RSWITCH3, the Transfer and Bitrate drop to 0