# InfoScale CI Results

| Iteration | Setup | Result | Attempts |
|-----------|-------|--------|----------|
| [direct](direct) | Cinder and Nova run on a node of the InfoScale cluster and use the volumes directly. | PASSED | 1 |
| [nfs-export](nfs-export) | Cinder and Nova run on a host outside the InfoScale cluster and attach the volumes through NFS exports. | PASSED | 1 |
