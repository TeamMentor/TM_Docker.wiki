Page with multiple useful docker commands

* get all images that have 'none' in the label: ```docker images | grep none | awk '{ print $3; } ```
* delete all images that have 'none' in the label ```docker rmi $(docker images | grep none | awk '{ print $3; }')```
