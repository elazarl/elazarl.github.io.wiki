# Interesting points

Overall, NVMe looks really refreshing and well thought out. Many of the features
you'd expect from a modern block device were already thought over, and spec'ed.

### Fused operations = CAS

NVMe, allows fused operations, which would happen atomically, either both would happen, or none at all.

### Sanitize = burn all data

### SES = Secure erase

## Things I do not yet understand

Directives.

What about caches in SES?