In this small tutorial, we will see ways to interact with QEMU execution in order to either prototype a software solution that can be ported to DevtefoFlex with hardware instrumentation, or for interacting with system elements that are not present in DevteroFlex FPGA's half.

## Introduction of QEMU

QEMU has multiple modes of execution:
1. QEMU-KVM serves as an hypervisor for hardware virtualisation allowing to execute the guest as a virtual machine. 
2. QEMU system-mode and user-mode emulation, both of these make use of JIT (Just In Time) interpretation of the guest ISA named TCG.
User-mode can only execute programs that do not make use of system elements (e.g. devices, OS), and system-mode emulates the full system (booting process, hardware, OS, devices, network, etc) allowing to run programs identically as you would in the actual system.

### Why use emulation and not virtualisation?

Virtualisation is around an order of magnitude faster that emulation, as instead of interpreting the ISA execution you are executing using the actual hardware. This has two downsides: 
1) The guest ISA and host ISA must be identical. 
2) Virtualisation enables no extra control or tracing of execution that allowed by hardware support.

The first can be overcome by having hardware with the target ISA and virtualisation support. But the second drawback is hard to overcome, you can not instrument existing hardware when making use of virtualization and are restricted to pre-existing hardware support. While there are hardware features to allow some kind of instrumentation/tracing (e.g. Intel PT - Processor Trace), it is very limited.

On the other hand emulation of the guest ISA allows you to instrument instruction execution, add new system state, support new instructions, change instruction behaviour and much more. Emulation allows this with abstracting in software all state, there's a structure storing the ISA state (regs, PC, etc), you emulate instruction execution using host functions, etc. Using emulation can help you to either prototype in software before implementing hardware support in DevteroFlex as it exposes more or less the same amount of events than QEMU emulation.

Sometimes you must change QEMU emulation in cases you are required to add functionality to existing execution: 

DevteroFlex memory hierarchy acts as a cache of the host memory, if an memory instruction is not supported in the FPGA and must execute in the host. This implies that before actually executing a memory operation in QEMU, you must first synchronise the page in the FPGA in case it was previously pushed there, so we instrumented memory operations to callback a synchronisation routine.
