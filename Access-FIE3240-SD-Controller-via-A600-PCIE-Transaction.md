
Purpose: 
We 'd to do the prototype that pcie communication between FPGA board and A600. So that customer can program their IP design and verified with A600.

Environment Description: 
FPGA boad(EP mode) : FIE3240  contain SDC021 controller and Xilinx controller

SDC : 0x50500000 

PCIE : configure inbound / outbound as below by xilinx tool.

![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-1.png)




Below two figures show how Xilinx do address translation:

![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-2.png)

![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-3.png)



A600(RC mode) :  DWC pcie1 controller.  (pcie1 connector is TYPC interface.) 

AXI address:  0x6000_0000~0x7fff_ffff

Connection : type C cable (cabale 上下有方向性)

![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-4.png)


**Principle : **

Step1:  How to access the sdc021 register
After pcie initial sequence, A600 & FIE3240 pcie go into L0 state. RC can access the xilinx pcie configuration space. Configure RC’s outbound and set EP’s pcie addr. RC can access SDC021 .

![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-5.png)


Step2:  How to handle the sdc021 interrupt
If sdc021 generates  interrupt by some event(ex: card detect and cmdX) ,Xilinx will issue  MSI (memory transaction) to notify RC.

MSI address and data issued from EP determined by the program value which a600 write to xilinx pcie configuration space.

![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-6.png)


MSI verify :  RC’s  dwc pcie controller will do address translating(need to set inbound)  and verify the msi address is match dwc pcie control setting (DBI+0x820)


![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-7.png)

Implement: 
1.DTS: modify the sd controller base to locate in the pcie1 axi range.

 ![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-8.png)


2.Set A600 inbound/outbound window in driver.  

3.Remember to enable EP’s bus master / Mem . 

4.Set  EP’s MSI addr/data.

5.Enable  RC’s MSI function.

![](https://github.com/FaradayA600Platform/A600/blob/main/pcie-9.png)






