## Overview
The point of this page is to understand the intricacies of Qemu Guest Ram representations, with the ultimate goal being to track dirtied pages in RAM on the destination.

[A quick overview](http://blog.vmsplice.net/2016/01/qemu-internals-how-guest-physical-ram.html)

[Another overview of memory management](https://github.com/aosp-mirror/platform_external_qemu/blob/master/docs/QEMU-MEMORY-MANAGEMENT.TXT) (this article also mentions dirty page tracking)
[Dirty page tracking](https://lists.gnu.org/archive/html/qemu-devel/2016-01/msg00964.html)

## Architecture
From what I understand DIMM is our standard RAM board, with multiple random access memory chips on one board. Hotplugging is a way of just adding more RAM boards, like you would by sticking an extra stick into your computer.
DIMMs are modeled through the creation of a "pc-dimm" device, and to hotplug more DIMM is to create a new pc-dimm device. As the above article says, the RAM isn't "in" the pc-dimm device, but rather, each pc-dimm device must be associated with one memory-backend object (1:1).
![diagram](http://4.bp.blogspot.com/-vltgZvAGndU/Vo-AE3tnPVI/AAAAAAAAAhE/4Fv88OYrs4I/s1600/qemu-memory-design.png)

Memory in the memory-backend is constituted throught memory-mapped RAMBlocks. These RAMBlocks exist in a "global RAM address space". Each block has a unique ID as well. RAMBlocks also contain a ram_adrr_t offset, which in my estimation, is used to determine where a given Block resides in the RAM address space. There exists functions, namely `qemu_get_ram_ptr()`, which translates a ram_addr_t into its corresponding address in the QEMU Host process, and `qemu_ram_addr_from_host()`, which does the opposite. The Virtual CPU never sees these ram_addr_t addresses. Instead, it will deal in the addresses of its virtual physical address space

The physical address space (see above diagram) is that the virtual CPU reads and writes from. This memory is of course paged, where pages can be unassigned or mapped to a specific memory region. In this way, the physical address space is broken down into various **memory regions**

There exists memory regions for the following:
* Regions of RAM pages
* Regions of ROM pages (read only)
* Regions of I/O pages (used to interact with virtual hardware)
As seen in the diagram, the relation from the physical address space and the memory regions is one-to-multiple.

[This is also helpful](https://github.com/qemu/qemu/blob/master/docs/devel/memory.txt)

[Dirty Ram tracking](https://www.linux-kvm.org/images/6/66/2012-forum-live-migration.pdf)

 