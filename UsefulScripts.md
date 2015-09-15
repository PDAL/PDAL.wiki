The following bash script will create a file of every type of LAS point format:

```
#!/bin/bash

for version in 0 1 2 3 4
do

    for format in 0 1 2 3
    do
    echo $version $format
    pdal translate jack.laz jack-1.$version-pf-$format.las --writers.las.format=$format --writers.las.minor_version=$version
    pdal translate jack.laz jack-1.$version-pf-$format.laz --writers.las.format=$format --writers.las.minor_version=$version

    done;
done;