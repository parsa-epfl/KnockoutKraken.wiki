# AWS
### Running aws_build_dcp.sh script
```

***<*** Vivado v2018.3 (64-bit)
  **** SW Build 2405991 on Thu Dec  6 23:36:41 MST 2018
  **** IP Build 2404404 on Fri Dec  7 01:43:56 MST 2018
    ** Copyright 1986-2018 Xilinx, Inc. All Rights Reserved.Sourcing tcl script '~/.Xilinx/Vivado/Vivado_init.tcl'
source create_dcp.tcl -notrace
invalid command name "aws::make_ipi"
    while executing
"aws::make_ipi"
    (file "create_dcp.tcl" line 6)
Vivado%
```

#### Solution:
Make sure to source all requiered files.
See [aws-fpga](https://github.com/aws/aws-fpga) installation by following this [guide](https://github.com/aws/aws-fpga/blob/master/hdk/cl/examples/hello_world_hlx/README.md). 
Snippet from guide:
________________________________________________________________
#### Setup HLx Environment

Clone the github and setup the HDK environment
```
    $ git clone https://github.com/aws/aws-fpga.git $AWS_FPGA_REPO_DIR
    $ cd $AWS_FPGA_REPO_DIR
    $ source hdk_setup.sh
```
To setup the HLx Environment, run the following commands:
```
    $ mkdir -p ~/.Xilinx/Vivado
    $ echo 'source $::env(HDK_SHELL_DIR)/hlx/hlx_setup.tcl' >> ~/.Xilinx/Vivado/Vivado_init.tcl
```
NOTE: This modifies Vivado defaults, it is recommended you remove this if you wish to run non-HLx examples.

For more information please see: [HLx Setup Instructions](https://github.com/aws/aws-fpga/blob/master/hdk/docs/IPI_GUI_Vivado_Setup.md).
________________________________________________________________

### Running aws_build_dcp.sh script
```
INFO: [IP_Flow 19-1839] IP Catalog is up to date.
INFO: [make_faas 10-1] Finished setting up project armflex for enhanced FaaS flow with Vivado HLx.
ERROR: [Vivado 12-172] File or Directory '$AWS_FPGA_REPO_DIR/hdk/common/shell_v04261818/design/ip/axi_register_slice/sim/axi_register_slice.v' does not exist
```
#### Solution:
???
