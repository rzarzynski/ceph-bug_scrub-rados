Since using Nautilus the data distribution is an absolute nightmare. We never had issues on Luminous.
Look at this please. I added those empty disks yesterday and nothing happened (rebalance is running but not sure its using them). The worst is OSD 15, it fills up the most, I already had to set it weight to 0 and its still filling it up. I had to down/out it. This should never happen.
And no that PG autobalancer is off because it doens't work whilst cluster is in ERR/WARN state anyway. Not sure what changed in the code but its BAD. 

<pre>
14   hdd 9.09470  1.00000 9.1 TiB 5.8 TiB 5.8 TiB 125 KiB   13 GiB 3.3 TiB 63.95 2.10 112     up 
19   hdd 9.09470  1.00000 9.1 TiB 5.6 TiB 5.6 TiB  88 KiB   12 GiB 3.5 TiB 61.50 2.02 102     up 
22   hdd 9.09470  1.00000 9.1 TiB 6.2 TiB 6.2 TiB 335 KiB   14 GiB 2.9 TiB 68.32 2.24 121     up 
25   hdd 9.09470  1.00000 9.1 TiB 5.1 TiB 5.1 TiB  96 KiB   11 GiB 4.0 TiB 56.07 1.84  97     up 
30   hdd 9.09470  1.00000 9.1 TiB 4.9 TiB 4.9 TiB  64 KiB   11 GiB 4.2 TiB 53.89 1.77  89     up 
33   hdd 9.09470  1.00000 9.1 TiB 5.6 TiB 5.6 TiB  57 KiB   12 GiB 3.5 TiB 62.06 2.03 105     up 
34   hdd 9.09470  1.00000 9.1 TiB 6.2 TiB 6.2 TiB  44 KiB   14 GiB 2.9 TiB 67.93 2.23 121     up 
35   hdd 9.09470  1.00000 9.1 TiB 3.9 TiB 3.9 TiB  19 KiB  9.2 GiB 5.2 TiB 43.24 1.42  71     up 
12   hdd 9.09470  1.00000 9.1 TiB 5.3 TiB 5.3 TiB  56 KiB   12 GiB 3.8 TiB 58.45 1.92 100     up 
16   hdd 9.09470  1.00000 9.1 TiB 4.2 TiB 4.2 TiB  28 KiB  9.8 GiB 4.9 TiB 46.62 1.53  79     up 
17   hdd 9.09470  1.00000 9.1 TiB 6.4 TiB 6.4 TiB 108 KiB   14 GiB 2.7 TiB 70.81 2.32 119     up 
20   hdd 9.09470  1.00000 9.1 TiB 5.8 TiB 5.8 TiB  48 KiB   13 GiB 3.3 TiB 63.82 2.09 105     up 
23   hdd 9.09470  1.00000 9.1 TiB 5.7 TiB 5.6 TiB  60 KiB   13 GiB 3.4 TiB 62.16 2.04 107     up 
26   hdd 9.09470  1.00000 9.1 TiB 6.7 TiB 6.7 TiB 195 KiB   14 GiB 2.4 TiB 73.69 2.42 131     up 
28   hdd 9.09470  1.00000 9.1 TiB 5.7 TiB 5.6 TiB  52 KiB   12 GiB 3.4 TiB 62.19 2.04 109     up 
31   hdd 9.09470  1.00000 9.1 TiB 3.8 TiB 3.8 TiB  41 KiB  9.0 GiB 5.3 TiB 41.68 1.37  69     up 
13   hdd 9.09470  1.00000 9.1 TiB 5.4 TiB 5.4 TiB  32 KiB   12 GiB 3.6 TiB 59.91 1.96 102     up 
15   hdd       0  1.00000 9.1 TiB 7.6 TiB 7.6 TiB 112 KiB   16 GiB 1.5 TiB 83.69 2.74 147     up 
18   hdd 9.09470  1.00000 9.1 TiB 4.7 TiB 4.7 TiB 198 KiB   10 GiB 4.4 TiB 51.60 1.69  87     up 
21   hdd 9.09470  1.00000 9.1 TiB 4.3 TiB 4.3 TiB   4 KiB   10 GiB 4.8 TiB 47.49 1.56  77     up 
24   hdd 9.09470  1.00000 9.1 TiB 6.3 TiB 6.3 TiB  64 KiB   14 GiB 2.8 TiB 68.91 2.26 122     up 
27   hdd 9.09470  1.00000 9.1 TiB 6.0 TiB 6.0 TiB 298 KiB   13 GiB 3.1 TiB 65.78 2.16 113     up 
29   hdd 9.09470  1.00000 9.1 TiB 5.2 TiB 5.2 TiB 147 KiB   11 GiB 3.9 TiB 57.38 1.88 102     up 
32   hdd 9.09470  1.00000 9.1 TiB 4.6 TiB 4.6 TiB 317 KiB   10 GiB 4.5 TiB 50.64 1.66  84     up 
37   hdd 9.09470  1.00000 9.1 TiB 2.1 TiB 2.1 TiB  32 KiB  5.0 GiB 7.0 TiB 22.62 0.74  31     up 
39   hdd 9.09470  1.00000 9.1 TiB 1.8 TiB 1.8 TiB  88 KiB  4.2 GiB 7.3 TiB 19.32 0.63  29     up 
41   hdd 9.09470  1.00000 9.1 TiB 1.9 TiB 1.9 TiB  44 KiB  4.5 GiB 7.2 TiB 21.13 0.69  32     up 
43   hdd 9.09470  1.00000 9.1 TiB 2.8 TiB 2.8 TiB  56 KiB  6.3 GiB 6.3 TiB 30.67 1.01  43     up 
45   hdd 9.09470  1.00000 9.1 TiB 2.9 TiB 2.9 TiB  48 KiB  6.8 GiB 6.2 TiB 32.09 1.05  53     up 
46   hdd 9.09470  1.00000 9.1 TiB 2.7 TiB 2.7 TiB  48 KiB  6.3 GiB 6.4 TiB 29.54 0.97  45     up 
48   hdd 9.09470  1.00000 9.1 TiB 2.5 TiB 2.5 TiB  44 KiB  5.7 GiB 6.6 TiB 27.77 0.91  41     up 
50   hdd 9.09470  1.00000 9.1 TiB 1.9 TiB 1.9 TiB  76 KiB  4.4 GiB 7.2 TiB 21.01 0.69  28     up 
36   hdd 9.09470  1.00000 9.1 TiB 1.7 TiB 1.7 TiB  32 KiB  4.1 GiB 7.4 TiB 18.77 0.62  31     up 
38   hdd 9.09470  1.00000 9.1 TiB 2.3 TiB 2.3 TiB  28 KiB  5.5 GiB 6.8 TiB 25.44 0.83  37     up 
40   hdd 9.09470  1.00000 9.1 TiB 2.2 TiB 2.2 TiB  56 KiB  5.1 GiB 6.9 TiB 24.52 0.80  40     up 
42   hdd 9.09470  1.00000 9.1 TiB 2.3 TiB 2.2 TiB  60 KiB  5.2 GiB 6.8 TiB 24.78 0.81  34     up 
44   hdd 9.09470  1.00000 9.1 TiB 2.6 TiB 2.6 TiB  36 KiB  5.9 GiB 6.5 TiB 28.75 0.94  46     up 
47   hdd 9.09470  1.00000 9.1 TiB 2.6 TiB 2.6 TiB  64 KiB  5.9 GiB 6.5 TiB 28.69 0.94  42     up 
49   hdd 9.09470  1.00000 9.1 TiB 2.1 TiB 2.1 TiB  52 KiB  4.8 GiB 7.0 TiB 22.79 0.75  34     up 
51   hdd 9.09470  1.00000 9.1 TiB 2.1 TiB 2.1 TiB  36 KiB  4.9 GiB 7.0 TiB 23.44 0.77  35     up 
52   hdd 9.09470  1.00000 9.1 TiB  15 GiB  14 GiB  28 KiB 1024 MiB 9.1 TiB  0.17 0.01   0     up 
53   hdd 9.09470  1.00000 9.1 TiB  20 GiB  19 GiB   4 KiB 1024 MiB 9.1 TiB  0.22 0.01   0     up 
54   hdd 9.09470  1.00000 9.1 TiB  11 GiB  10 GiB  28 KiB 1024 MiB 9.1 TiB  0.12 0.00   0     up 
55   hdd 9.09470  1.00000 9.1 TiB  17 GiB  16 GiB   4 KiB 1024 MiB 9.1 TiB  0.18 0.01   0     up 
56   hdd 9.09470  1.00000 9.1 TiB  19 GiB  18 GiB   8 KiB 1024 MiB 9.1 TiB  0.20 0.01   0     up 
57   hdd 9.09470  1.00000 9.1 TiB  21 GiB  20 GiB   4 KiB 1024 MiB 9.1 TiB  0.22 0.01   0     up 
58   hdd 9.09470  1.00000 9.1 TiB  21 GiB  20 GiB  12 KiB 1024 MiB 9.1 TiB  0.22 0.01   0     up 
59   hdd 9.09470  1.00000 9.1 TiB  21 GiB  20 GiB  20 KiB 1024 MiB 9.1 TiB  0.22 0.01   0     up 
60   hdd 9.09470  1.00000 9.1 TiB  19 GiB  18 GiB   4 KiB 1024 MiB 9.1 TiB  0.21 0.01   0     up 
61   hdd 9.09470  1.00000 9.1 TiB  13 GiB  12 GiB  20 KiB 1024 MiB 9.1 TiB  0.14 0.00   0     up 
62   hdd 9.09470  1.00000 9.1 TiB  19 GiB  18 GiB  28 KiB 1024 MiB 9.1 TiB  0.20 0.01   0     up 
63   hdd 9.09470  1.00000 9.1 TiB  20 GiB  19 GiB  16 KiB 1024 MiB 9.1 TiB  0.21 0.01   0     up 
64   hdd 9.09470  1.00000 9.1 TiB  19 GiB  18 GiB  28 KiB 1024 MiB 9.1 TiB  0.20 0.01   0     up 
65   hdd 9.09470  1.00000 9.1 TiB  19 GiB  18 GiB  20 KiB 1024 MiB 9.1 TiB  0.21 0.01   0     up 
66   hdd 9.09470  1.00000 9.1 TiB  20 GiB  19 GiB   8 KiB 1024 MiB 9.1 TiB  0.21 0.01   0     up 
67   hdd 9.09470  1.00000 9.1 TiB  20 GiB  19 GiB  12 KiB 1024 MiB 9.1 TiB  0.22 0.01   0     up
</pre>

<pre>
ID  CLASS WEIGHT    TYPE NAME                     STATUS REWEIGHT PRI-AFF 
 -1       542.11450 root default                                          
-19        72.75757     host fsn-1-dc4-s3-1035753                         
 14   hdd   9.09470         osd.14                    up  1.00000 1.00000 
 19   hdd   9.09470         osd.19                    up  1.00000 1.00000 
 22   hdd   9.09470         osd.22                    up  1.00000 1.00000 
 25   hdd   9.09470         osd.25                    up  1.00000 1.00000 
 30   hdd   9.09470         osd.30                    up  1.00000 1.00000 
 33   hdd   9.09470         osd.33                    up  1.00000 1.00000 
 34   hdd   9.09470         osd.34                    up  1.00000 1.00000 
 35   hdd   9.09470         osd.35                    up  1.00000 1.00000 
-16        72.75757     host fsn-1-dc4-s3-1060345                         
 12   hdd   9.09470         osd.12                    up  1.00000 1.00000 
 16   hdd   9.09470         osd.16                    up  1.00000 1.00000 
 17   hdd   9.09470         osd.17                    up  1.00000 1.00000 
 20   hdd   9.09470         osd.20                    up  1.00000 1.00000 
 23   hdd   9.09470         osd.23                    up  1.00000 1.00000 
 26   hdd   9.09470         osd.26                    up  1.00000 1.00000 
 28   hdd   9.09470         osd.28                    up  1.00000 1.00000 
 31   hdd   9.09470         osd.31                    up  1.00000 1.00000 
-13        63.66287     host fsn-1-dc4-s3-1060346                         
 13   hdd   9.09470         osd.13                    up  1.00000 1.00000 
 15   hdd         0         osd.15                    up  1.00000 1.00000 
 18   hdd   9.09470         osd.18                    up  1.00000 1.00000 
 21   hdd   9.09470         osd.21                    up  1.00000 1.00000 
 24   hdd   9.09470         osd.24                    up  1.00000 1.00000 
 27   hdd   9.09470         osd.27                    up  1.00000 1.00000 
 29   hdd   9.09470         osd.29                    up  1.00000 1.00000 
 32   hdd   9.09470         osd.32                    up  1.00000 1.00000 
-22        72.75757     host fsn-1-dc4-s3-1065722                         
 37   hdd   9.09470         osd.37                    up  1.00000 1.00000 
 39   hdd   9.09470         osd.39                    up  1.00000 1.00000 
 41   hdd   9.09470         osd.41                    up  1.00000 1.00000 
 43   hdd   9.09470         osd.43                    up  1.00000 1.00000 
 45   hdd   9.09470         osd.45                    up  1.00000 1.00000 
 46   hdd   9.09470         osd.46                    up  1.00000 1.00000 
 48   hdd   9.09470         osd.48                    up  1.00000 1.00000 
 50   hdd   9.09470         osd.50                    up  1.00000 1.00000 
-25        72.75757     host fsn-1-dc4-s3-1065723                         
 36   hdd   9.09470         osd.36                    up  1.00000 1.00000 
 38   hdd   9.09470         osd.38                    up  1.00000 1.00000 
 40   hdd   9.09470         osd.40                    up  1.00000 1.00000 
 42   hdd   9.09470         osd.42                    up  1.00000 1.00000 
 44   hdd   9.09470         osd.44                    up  1.00000 1.00000 
 47   hdd   9.09470         osd.47                    up  1.00000 1.00000 
 49   hdd   9.09470         osd.49                    up  1.00000 1.00000 
 51   hdd   9.09470         osd.51                    up  1.00000 1.00000 
-28        72.75757     host fsn-1-dc4-s3-1066329                         
 52   hdd   9.09470         osd.52                    up  1.00000 1.00000 
 53   hdd   9.09470         osd.53                    up  1.00000 1.00000 
 54   hdd   9.09470         osd.54                    up  1.00000 1.00000 
 55   hdd   9.09470         osd.55                    up  1.00000 1.00000 
 56   hdd   9.09470         osd.56                    up  1.00000 1.00000 
 57   hdd   9.09470         osd.57                    up  1.00000 1.00000 
 58   hdd   9.09470         osd.58                    up  1.00000 1.00000 
 59   hdd   9.09470         osd.59                    up  1.00000 1.00000 
-31        72.75757     host fsn-1-dc4-s3-1066330                         
 60   hdd   9.09470         osd.60                    up  1.00000 1.00000 
 61   hdd   9.09470         osd.61                    up  1.00000 1.00000 
 62   hdd   9.09470         osd.62                    up  1.00000 1.00000 
 63   hdd   9.09470         osd.63                    up  1.00000 1.00000 
 64   hdd   9.09470         osd.64                    up  1.00000 1.00000 
 65   hdd   9.09470         osd.65                    up  1.00000 1.00000 
 66   hdd   9.09470         osd.66                    up  1.00000 1.00000 
 67   hdd   9.09470         osd.67                    up  1.00000 1.00000
</pre>

<pre>
    pgs:     6515347/169178931 objects degraded (3.851%)
             77130467/169178931 objects misplaced (45.591%)
             652 active+remapped+backfill_wait
             322 active+clean
             89  active+undersized+degraded+remapped+backfill_wait
             58  active+undersized+degraded+remapped+backfilling
             54  active+remapped+backfill_wait+backfill_toofull
             33  active+remapped+backfilling
</pre>
