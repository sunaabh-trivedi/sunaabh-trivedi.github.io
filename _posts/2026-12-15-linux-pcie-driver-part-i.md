---
layout: post
title: "Linux PCIe driver - Part I"
date: 2026-12-15
categories: systems
---

I want to learn about PCIe drivers: how they're written, how they interact with hardware, etc. There is a QEMU device designed expressly for this purpose: the [QEMU edu device](https://www.qemu.org/docs/master/specs/edu.html). Since I'd recently been messing around with KVM and QEMU on my Raspberry Pi 5, I figured it would be a great time to start experimenting with this and write a driver for it.

# Setup and Investigation

Step 1 is of course getting a VM up and running with this edu device present. This can be done by passing `-device edu` into the QEMU CLI command when launching the VM. 

Once the VM boots, we can confirm that the device is present:
```
sunaabh@localhost:~/pcie$ lspci
00:00.0 Host bridge: Red Hat, Inc. QEMU PCIe Host bridge
00:01.0 Unclassified device [00ff]: Device 1234:11e8 (rev 10)
```

where the PCI ID of the edu device is indeed `1234:11e8` according to the edu device documentation. We can look a bit closer to get a feel for the capabilities of the device:
```
sunaabh@localhost:~/pcie$ sudo lspci -vvv
00:00.0 Host bridge: Red Hat, Inc. QEMU PCIe Host bridge
        Subsystem: Red Hat, Inc. Device 1100
        Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
        Status: Cap- 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-

00:01.0 Unclassified device [00ff]: Device 1234:11e8 (rev 10)
        Subsystem: Red Hat, Inc. Device 1100
        Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
        Status: Cap+ 66MHz- UDF- FastB2B- ParErr- DEVSEL=fast >TAbort- <TAbort- <MAbort- >SERR- <PERR- INTx-
        Interrupt: pin A routed to IRQ 255
        Region 0: Memory at 10000000 (32-bit, non-prefetchable) [disabled] [size=1M]
        Capabilities: [40] MSI: Enable- Count=1/1 Maskable- 64bit+
                Address: 0000000000000000  Data: 0000
```
which tells us that the device is capable of generating MSIs (among other things)

This also tells us that the device has memory at `0x10000000` which we can further qualify by looking at the `sysfs` entry for the device:
```
sunaabh@localhost:~/pcie$ cat /sys/bus/pci/devices/0000\:00\:01.0/resource
0x0000000010000000 0x00000000100fffff 0x0000000000040200
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
0x0000000000000000 0x0000000000000000 0x0000000000000000
```
[Documentation](https://www.kernel.org/doc/Documentation/filesystems/sysfs-pci.txt) tells us that the resource tells us information about the 6 PCI BARs mapped for the device, plus the expansion ROM. Since our device only has one BAR at `0x10000000`, we can see only the first line populated. The entry can be read as:

```
start              end                flags
0x0000000010000000 0x00000000100fffff 0x0000000000040200
```
where flags corresponds to Linux's `IORESOURCE_*` flags defined [here](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/include/linux/ioport.h). `0x40200` is `IORESOURCE_MEM` (*i.e*., a memory-mapped BAR) and `IORESOURCE_SIZEALIGN` (the size indicates the required alignment).

Notably, these resource entries are populate during PCIe enumeration by Linux in a `struct resource` :
```
struct resource {
	resource_size_t start;
	resource_size_t end;
	const char *name;
	unsigned long flags;
	unsigned long desc;
	struct resource *parent, *sibling, *child;
};
```
and `sysfs` reads this out of the `dev->resource[]` via the `resource_show` callback.

# Probing
Now that we know a bit about how Linux information regarding the BARs, we need to actually map the memory associated with the BAR into our driver. We will do this when **probing** the device.

The first thing to do is define a struct to hold information about our device. Many of these entries will be clearer later, but importantly it holds a pointer to the actual `struct pci_dev` of our PCIe device. This is what Linux hands to our driver when it tries to probe.
```
struct edu_dev  {
    struct pci_dev *pdev;
    void __iomem *bar0;
    
    struct miscdevice miscdev;
    struct mutex lock;
};
```

The probe is the entry-point of the driver, 
```
static int edu_probe(struct pci_dev *pdev, const struct pci_device_id *id)
{
	 struct edu_dev *dev;
	 int ret;
	
	 dev = devm_kzalloc(&pdev->dev, sizeof(*dev), GFP_KERNEL);
	 if (!dev)
			 return -ENOMEM;
	
	 dev->pdev = pdev;
	 mutex_init(&dev->lock);
	
	 ret = pcim_enable_device(pdev);
	 if(ret)
		 return ret;
	
	 dev->bar0 = pcim_iomap_region(pdev, 0, "edu");
	 if(IS_ERR(dev->bar0))
		 return PTR_ERR(dev->bar0);
	
	 dev->miscdev.minor = MISC_DYNAMIC_MINOR;
	 dev->miscdev.name = "edu0";
	 dev->miscdev.fops = &edu_fops;
	 dev->miscdev.parent = &pdev->dev;
	
	 pci_set_drvdata(pdev, dev);
	
	 ret = misc_register(&dev->miscdev);
	if(ret)
			return ret;
	dev_info(&pdev->dev, "EDU device ready\n");
	return 0;
}
```

The first important call here is the call to `pcim_iomap_region`, declared as: 
`void __iomem *pcim_iomap_region(struct pci_dev *pdev, int bar, const char *name)` in [`drivers/pci/devres.c`](https://elixir.bootlin.com/linux/v7.3.1/source/drivers/pci/devres.c#L593). 

This performs two distinct operations:
1. **Resource reservation**: Internally, this dispatches into the aforementioned resource framework in Linux via `pci_request_region()` and eventually calls `__request_region` which effectively just adds an entry to an internal tree of busy resource regions, which lets our driver reserve the resource. 
2. **Virtual Mapping**: It then calls `pci_iomap(pdev, bar, 0)` which actually reserves kernel VA space and creates the mapping to the BAR and returns the (virtual) address.  Internally, it just calls `ioremap()`.

> On arm, this just allocates kernel virtual memory with `__get_vm_area_caller` and `vmap_page_range` creates a mapping in the kernel page tables with  `Device-nGnRE` memory attributes

The `pcim_` interface additionally registers the resource reservation and mapping with Linux's device-resource management framework (`devres`), ensuring that they are released automatically when the driver is detached. This means we don’t have to (read: can’t forget to) free this memory manually in our driver, which is great!

The other important thing we do in the probe is enable the device with `pcim_enable_device()`, which dispatches into the Linux PCI core to enable I/O and memory and do generic PCI initialisation. Most important here is enabling memory address decoding in the device's PCI command register, which tells the device to actually respond to accesses to its BARs. 

With this we will see this line in the output of `lspci -vv`:
```
Control: I/O- Mem- BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
```

change into this line:
```
Control: I/O- Mem+ BusMaster- SpecCycle- MemWINV- VGASnoop- ParErr- Stepping- SERR- FastB2B- DisINTx-
```
(`Mem-` has become `Mem+` indicating we have enabled the memory space)

# ioctl

Now that we've enabled the device and registered the kernel, we want to actually do stuff with the device. We can do this from a userspace program by implementing an `ioctl`. The edu device exposes a really simple register that computes a factorial on anything written into it, with a status bit to let SW know when its ready. 

This means we can write a really simple `ioctl` which will just:
1. Write a value into the factorial register
2. Poll the status until its ready
3. Read back the factorial register and return it

An `ioctl` is called on a file descriptor with a command, as well as some arguments (if needed). We'll need to define this API for our driver, so a userspace application can ask for a factorial. The standard `ioctl` API mandates a function signature like this:
```
static long edu_ioctl(struct file *file,
                           unsigned int cmd,
                           unsigned long arg)
```

and so our driver needs some way to get from the `struct file` that Linux gives it to our `struct edu_dev`. This is where the `miscdevice` subsystem we used to register the device comes in handy. We can look inside the `struct file` to find the `struct miscdevice` registered with it, and then use some pointer magic to grab the `struct edu_dev`:
```
// grab the edu device pointer
struct miscdevice *misc = file->private_data;
struct edu_dev *dev = container_of(misc, struct edu_dev, miscdev);
```

Then we just process the arguments (never use userspace buffers directly), lock the critical section and call the actual driver function responsible for talking to the device.
```
switch(cmd)     {
    case EDU_IOCTL_FACTORIAL:
        if(copy_from_user(&req, (void __user *)arg, sizeof(req)))
		    return -EFAULT;
		        
        mutex_lock(&dev->lock);
        ret = edu_factorial(dev, req.input, &req.result);
        mutex_unlock(&dev->lock);
            
        if(ret)
            return ret;
            
        if(copy_to_user((void __user *)arg, &req, sizeof(req)))
            return -EFAULT;
                
        return 0;
        
    default:
	    return 0;
```

An interesting point here is the `cmd` used to dispatch the correct `ioctl`. This could really be any unique integer that specifies a command, since this is our toy driver and we don't need to worry about compatibility. However, Linux does have a set of conventions for defining the command. It divides the 32-bit number into:
1. 8-bit **type** - usually a character
2. 8-bit **number** - a unique ID for each type
3. 14-bit **size** - the size of the argument 
4. 2-bit **direction** - specifies whether the argument is passed into the kernel (`_IOW`,) out of it (`IOR`), or both (`_IOWR`).

Linux [defines a macro](https://elixir.bootlin.com/linux/v7.3.1/source/include/uapi/asm-generic/ioctl.h) that abstracts this away from the driver writer, and lets us just write:
```
#define EDU_IOCTL_FACTORIAL \
	_IOWR('E', 1, struct edu_factorial)
```

The main function itself does very little and is extremely simple:
```
static int edu_factorial(struct edu_dev *edu,
                         u32 input, u32 *result)
{
    u32 status;
    int ret;

    if (input > 12)
        return -ERANGE;

    iowrite32(input, edu->bar0 + EDU_REG_FACTORIAL);

    ret = readl_poll_timeout(
        edu->bar0 + EDU_REG_STATUS,
        status,
        !(status & EDU_STATUS_BUSY),
        10,
        1000000
    );

    if (ret)
        return ret;

    *result = ioread32(edu->bar0 + EDU_REG_FACTORIAL);

    return 0;
}
```

Perhaps the only interesting thing about this function is the `ioread32/write32` macros. These just wrap Linux's `readl/readw` for an `__iomem` address. This just keeps everything very explicit when handling MMIO, with which there are always special cases related to ordering, etc. The `__iomem` annotation in particular, which we also saw on our `dev->bar0`, is an annotation that lets static analysis tools like [Sparse](https://en.wikipedia.org/wiki/Sparse) find bugs related to IO memory accesses. The implementation of `readl/w` is anything but simple. Doing just a 32-bit register read means Linux needs to worry about memory ordering semantics, arch-specific code as well as CPU errata! That probably deserves a whole post of its own. 
# A Ghost Device
*how QEMU + KVM emulate the PCIe device*

To round this post off, I thought it would be cool to trace some of this code through KVM and QEMU, to get a feel for how the guest falls for the illusion of talking to a real device (let's not be too mean to the guest, this is a fairly convincing trick).

Linux exposes various tracepoints throughout the kernel to let us monitor events. This includes, for our purposes, monitoring KVM entry/exit and guest faults:

```
sudo -s
cd /sys/kernel/tracing

echo 1 > tracing_on

# enabling the following trace events
echo 1 > events/kvm/kvm_exit/enable
echo 1 > events/kvm/kvm_guest_fault/enable
echo 1 > events/kvm/kvm_entry/enable

cat trace_pipe
```

Running the userspace test on the guest while these traces are active gives us the following:
```
2664228.388499: kvm_guest_fault: ipa 0x10000000, hsr 0x93810046, hxfar 0xffff800083100008, pc 0xffff80007a950468
2664228.388535: kvm_guest_fault: ipa 0x10000000, hsr 0x93830006, hxfar 0xffff800083100020, pc 0xffff80007a950488
2664228.388542: kvm_guest_fault: ipa 0x10000000, hsr 0x93810006, hxfar 0xffff800083100008, pc 0xffff80007a9504ec
```
Looking at the IPA shows us that this is a guest fault caused by an access to the guest page starting at `0x10000000`, which is exactly where our BAR starts. Using the [online ESR decoder](https://esr.arm64.dev/#0x93810046) on the `ESR_EL2` register (hsr) tells us exactly that: a level 2 translation fault in accessing the value in `FAR_EL2` - the hyp fault address register (hxfar). It's clear that these entries correspond to:
1. A write to the factorial register at offset `0x08`: `hxfar=0xffff800083100008`
2. A read of the status register at offset `0x20`: `hxfar=0xffff800083100020`
3. A read of the factorial register at offset `0x08`: `hxfar=0xffff800083100008`

which matches the program's behaviour. We can also tell from this that guest Linux has mapped the EDU device MMIO at virtual address `0xffff800083100000`, and its stage 1 translation gives it the IPA `0x10000000`.

# Conclusion

This concludes my initial investigation into writing a PCIe driver. We got the fundamentals: Linux successfully probes the device, and we've got MMIO reads/writes working. As a bonus, I got some nice insight into KVM and QEMU device emulation as a result of doing all of this in a VM. Next, I'd like to actual get some DMA transfers going, which should be much more fun.
