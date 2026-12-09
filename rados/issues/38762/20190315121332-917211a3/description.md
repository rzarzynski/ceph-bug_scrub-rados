On Ubuntu Bionic trying to update repo package I got error:

E: Failed to fetch https://download.ceph.com/debian-mimic/dists/bionic/main/binary-amd64/Packages.bz2  File has unexpected size (13881 != 13883). Mirror sync in progress? [IP: 172.30.128.30 8080]
   Hashes of expected file:
    - Filesize:13883 [weak]
    - SHA256:91a7e695d565b6459adf32476400fb64aaf1c5f93265394a1e17770176f92e0e
    - SHA1:2f845c3715f38f689eeb75601ace099f73651a45 [weak]
    - MD5Sum:a1ced382b449dddacaea4b1da995388a [weak]
   Release file created at: Fri, 04 Jan 2019 17:24:09 +0000

After validate content in https://download.ceph.com/debian-mimic/dists/bionic/ I have found: 
 - Inrelease  is staled (04-Jan-2019 18:22)
 - Release.gpg is staled (04-Jan-2019 18:22)
 - all other files is up-to-date
