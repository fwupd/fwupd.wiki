### Tags
```
"Plugin": "flashrom"
"UpdateError": "/dev/mem mmap failed: Operation not permitted"

```
## Summary:

Needs iomem=relaxed

## Solution:
* Set iomem=relaxed on kernel commandline
