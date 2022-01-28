
Purpose: 
We 'd to do the prototype that pcie communication between FPGA board and A600. So that customer can program their IP design and verified with A600.

Environment Description: 
FPGA boad(EP mode) : FIE3240  contain SDC021 controller and Xilinx controller

SDC : 0x50500000 

PCIE : configure inbound / outbound as below by xilinx tool.




Below two figures show how Xilinx do address translation:



A600(RC mode) :  DWC pcie1 controller.  (pcie1 connector is TYPC interface.) 

AXI address:  0x6000_0000~0x7fff_ffff

Connection : type C cable (cabale 上下有方向性)



# # ### ## Principle : 

Step1:  How to access the sdc021 register
After pcie initial sequence, A600 & FIE3240 pcie go into L0 state. RC can access the xilinx pcie configuration space. Configure RC’s outbound and set EP’s pcie addr. RC can access SDC021 .

Step2:  How to handle the sdc021 interrupt
If sdc021 generates  interrupt by some event(ex: card detect and cmdX) ,Xilinx will issue  MSI (memory transaction) to notify RC.

MSI address and data issued from EP determined by the program value which a600 write to xilinx pcie configuration space.


MSI verify :  RC’s  dwc pcie controller will do address translating(need to set inbound)  and verify the msi address is match dwc pcie control setting (DBI+0x820)






