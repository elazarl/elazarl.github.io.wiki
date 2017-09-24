# Interesting points

Overall, NVMe looks really refreshing and well thought out. Many of the features
you'd expect from a modern block device were already thought over, and spec'ed.

Very interesting read.

I'll try to describe them in a high level way, to get the spirit, not
descending into how-exactly-physical-memory-regions-are-defined.

## Architecture

NVMe general flow is compatible with modern share-nothing architecture.

### Storage controllers can share

Multiple controllers can share physical blocks, and can speak to multiple
hosts (coordination between hosts is not in NVMe's scode).

### Share-nothing in Typical flow

The usual usage of NVMe should be:

  1. Create a single Admin Queue and Completion Queue
     (e.g., defined by writing to PCI registers)
  2. Write to those Queues to create a pair of I/O Submition and
     completion queue for each CPU.
  3. Each CPU would write a block to an LBA=Logical Block Address to
     its queue, and wait for its completion.
  4. Typical usage of the a queue, is writing one or more command, and
     notifying the controller when you're done (e.g., by incrementing the
     Queue's Doorbell register).

This way, no coordination is needed between physical CPUs to write or read
from the block device.

## Interesting features

### Fused operations = CAS

NVMe, allows fused operations, which would happen atomically, either both would happen, or none at all.

### Sanitize = burn all data

### SES = Secure erase

## Things I do not yet understand

### Directives
Not entirely sure I understand. Just Hints? Other usages?

### Secure Erase

What about caches in SES?

Why is aborting an action useful? You just enlarge a bit the
window of time it's cancelable, and it adds complexity.

Why forcing the host to keep PRPs of queues in memory? Shouldn't
it be implementation defined for memory constraint embedded systems?
Controllers might want to cache those anyhow, for speed.