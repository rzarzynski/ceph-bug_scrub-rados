Currently, under qa/suite/upgrade, we maintain multiple release versions. Our standard practice for a new release is to duplicate the previous version's directory.

Because each version has its own standalone configuration, updating common properties is highly inefficient. 
Specifically, when we need to add a new string to the ignorelist, a developer has to manually find and update the 
list inside every single version directory.

This is tedious, scales poorly, and creates a high risk of human error (e.g., missing a version folder during an update).

The solution could be to centralize the ignorelist (and maybe other common config) into 1 yaml file and symlink it to the versions
