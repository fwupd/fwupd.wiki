# May Contain Old Microcode

Processor microcode can be thought of runtime firmware for the CPU processor itself. It maps "high level" x86 instructions to hardware micro-opcodes that are specific to the processor. Microcode is supplied as an encrypted blob by CPU vendors like Intel and AMD and cannot be modified in any way by the end user. Only microcode signed by the processor vendor can be loaded onto the CPU.

In some cases, the processor vendor will issue a new microcode to address an issue, which may be security sensitive. This has been done many times in the past, e.g. to fix or mitigate the Spectre, Meltdown and Foreshadow security issues. In some cases microcode updates are even done to increase performance for a specific workload.

If a firmware is tagged as _containing old microcode_ it doesn't always mean that there is an unpatched security issue. Some microcode is vendor-specific, so for instance Lenovo might create an update on the LVFS that updates the version of microcode of CPUID 0x906ec from 0xd2 to 0xd3. Although Dell might be using the same processor, the motherboard hardware is not affected and no update will be prepared.
