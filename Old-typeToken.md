####
getTokenVectors() calculates the token-context position vectors for each token and save to files (corresponding to input file). Take "BrownNounsFull" for example of project name. This method outputs a folder "BrownNounsFull-tcFiles" which consists of all token-context position vectors in each file, a file "BrownNounsFull.tcfnames" to record these file names, and "BrownNounsFull.cxtFreq" and "BrownNounsFull.wrdFreq" files.
tc2tcmx() produces "BrownNounsFull.x.boolean.tcmx" token-context matrices for each type and "BrownNounsFull.tcmxfnames" to record these file names.

selectWFMXsubset() produces a file storing a feature-token weight matrix:
```
                morning/NN0	morning/NN2	person/NN0	person/NN2	solution/NN0	solution/NN2
abandonment/NN0	0	0	0	0	0	0
ability/NN0	0	0	0	0	0	0
ability/NN2	0	0	0	0	0	0
...
```

transposeWFMatrix() transposes the feature-token weight matrix to the token-feature weight matrix.

soccFromBooleanTCMX() takes the type-level pmi matrix, token-feature weight matrix and token-context boolean matrix and produces a pmi matrix for each type word. In this result pmi matrix, each token of the type has one corresponding row.