# NVMe 1.3 specification

Overall, NVMe looks really refreshing and well thought out. Many of the features
you'd expect from a modern block device were already thought over, and spec'ed.

Very interesting read.

I'll try to describe them in a high level way, to get the spirit, not
descending into how-exactly-physical-memory-regions-are-defined.

*Please Note:* The author have very little knowledge in block devices
in general, and in NVMe in particular, take everything in a grain of
salt. Do not hesitate to correct me by editing the wiki or emailing
me at elazarl at gmail.

## Architecture

NVMe general flow is compatible with modern share-nothing architecture.

### Storage controllers can share

Multiple controllers can share physical memory blocks, and can speak to multiple
hosts (coordination between hosts is not in NVMe's scope).

Chunks of memory are divided into distinct "namespaces" (which are kind-of like
partitions, in a regular drive). Each host and controller can write to multiple
namespaces.

### CPUs Share-nothing in Typical flow

The usual usage of NVMe should be:

  0. Create a single Admin Queue and Completion Queue
     (e.g. in PCIe, by writing to PCI registers).
  1. Features/capability discovery by writing the Identify command
     to the admin Queue.
  2. Write to those Queues to create a pair of I/O Submition and
     completion queue for each CPU.
  3. Each CPU would write a block to an LBA=Logical Block Address to
     its queue, and wait for its completion.
  4. Typical usage of the a queue, is writing one or more command, and
     notifying the controller when you're done (e.g. in PCIe, by incrementing the
     Queue's Doorbell register).

     Then, wait to an notification (e.g. in PCIe, interrupt)
     check the Completion Queue tail register and read the responses for
     the command, and know it's done.

*Note:* Queue do NOT imply any order. If you want to force A to happen after B,
write A to the Queue after B completion was received!

This way, no coordination is needed between physical CPUs to write or read
from the block device.

## Interesting features

### Virtualization

Virtualization is a first class citizen in the NVMe. Supported by SRV-IO
and by a VQ/VI features which can be confgured by the host and used
by a guest. If I understand correctly, guest should have a driver
that supports getting and using VQs from the host.

Very nice.

### Fused operations = CAS

NVMe, allows fused operations, which would happen atomically, either both would happen, or none at all.

Moreover, it offers a compare command, which could be used to create CAS
(and is probably only relevant for fused commands).

Very interesting.

### Queue priority

Each queue can have its own priority.

Very useful for, e.g., WAL which should be sent to disk ASAP, and
compaction which can finish at its leisure.

### Metadata

Controller can attach metadata for each block.

Metadata is guaranteed to be changed atomically with the block

Ideal for Full Disk Encryption, and error correction/discovery/

I wonder if it's useful for other things.

Speaking of CRC

### PRACT

Protection information can let the controller compute CRC for each
block, verify their integrity, and fail in case of integrity errors
without host intervention/

### "O_DIRECT", FUA=Force Unit Access

Standard way to ask controller to make sure your write
is not cached and non-volatile.

### Sanitize = burn all data

I don't really like the name, which gives the impression of something with a more limited
scope.

Smart thing which is standardized, if you need to erase data fast,
e.g., on a plane, and pilot ejected,
vendor can implement sanitation by always using full disk encryption, and
only deleting the key on sanitation.

SES=secure erase seems to be similar, but do not require sanitation
of caches. If I understand the differences correctly, SES should be used
if you expect an adversary to pick the disk from the trash,
sanitize should be used if you expect an adversary to grab
your entire machine in the next few moments.

## Things I do not yet understand

### Directives

Not entirely sure I understand. Just Hints? Other usages?

### RPMB

Not entirely sure I understand the motivation, and the usage.

Maybe for boot partition integrity.

### Secure Erase

Is it possible to erase securely a single block?

### CAS operation

What is the expected use case?

A WAL shared between two hosts

What is the latency penalty for failure? Is it worth it?

### Abort command

Why is aborting an action useful? You just enlarge a bit the
window of time it's cancelable, and it adds complexity.

### Queue PRPs

Why forcing the host to keep PRPs of queues in memory? Shouldn't
it be implementation defined for memory constraint embedded systems?
Controllers might want to cache those anyhow, for speed.

It's weird, on the one hand, you add complexity for the controller
by allowing Queues to be in non contiguous memory addresses, on the other hand you remove
complexity for the controller, by forcing the host to keep PRPs
in the entire lifetime of the NVMe driver.

(OTOH don't know anything about HW, it might make a lot of sense)

### Boot

Wouldn't a PIO interface just for the boot partition be useful,
for older BIOSes?
