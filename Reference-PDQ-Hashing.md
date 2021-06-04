PDQ, is a photo-hashing algorithm for general-purpose use. Hashes are 256 bits with hamming distance accompanied by a 0-100 quality metric which quantifies level of detail, e.g. for identifying blurry/featureless images. Hash-computation time is on the same order of magnitude as disk-read of image files.

PDQ currently the only matching signal type HMA supports. PDQ Hashes are created form each content/images submitted to the system. 
Once created these hashes are matched against an index of all hashes in the synced datasets. Based on system configuration matches are recorded and propagated. 

For more details of the algorithm itself and example implementations see [ThreatExchange/pdq](https://github.com/facebook/ThreatExchange/tree/master/pdq#readme)