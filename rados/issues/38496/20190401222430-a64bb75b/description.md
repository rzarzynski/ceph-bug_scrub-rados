<pre>
ID  CLASS    WEIGHT   REWEIGHT SIZE    USE     AVAIL   %USE  VAR  PGS TYPE NAME      
 -1          15.49471        -  15 TiB 5.6 TiB 9.0 TiB 38.15 1.00   - root default   
 -2           3.63739        - 3.6 TiB 1.3 TiB 2.3 TiB 37.10 0.97   -     host node1 
  6 blue_ssd  0.90970  1.00000 932 GiB 190 GiB 741 GiB 20.43 0.54 256         osd.6  
  1     prod  1.81850  0.95001 1.8 TiB 789 GiB 1.0 TiB 42.36 1.11 216         osd.1  
  2     prod  0.90919  0.85004 931 GiB 403 GiB 529 GiB 43.23 1.13 107         osd.2  
 -3           2.73329        - 1.8 TiB 561 GiB 1.3 TiB 30.03 0.79   -     host node2 
  0 blue_ssd  0.90970  1.00000 932 GiB 190 GiB 741 GiB 20.43 0.54 256         osd.0  
  3     prod  0.90900        0     0 B     0 B     0 B     0    0  64         osd.3  
  4     prod  0.91460  0.79999 937 GiB 371 GiB 566 GiB 39.57 1.04 112         osd.4  
 -4           2.74367        - 2.7 TiB 1.1 TiB 1.7 TiB 39.24 1.03   -     host node3 
 20 blue_ssd  0.90970  1.00000 932 GiB 190 GiB 741 GiB 20.42 0.54 256         osd.20 
 11     prod  0.45969  0.70006 471 GiB 238 GiB 233 GiB 50.51 1.32  55         osd.11 
 13     prod  0.45969  1.00000 471 GiB 228 GiB 243 GiB 48.48 1.27  62         osd.13 
 14     prod  0.91460  0.70006 937 GiB 446 GiB 490 GiB 47.64 1.25  99         osd.14 
 -9           3.63689        - 3.6 TiB 1.4 TiB 2.2 TiB 38.74 1.02   -     host node4 
  5     prod  0.90919  1.00000 931 GiB 369 GiB 562 GiB 39.66 1.04  97         osd.5  
  9     prod  1.81850  1.00000 1.8 TiB 759 GiB 1.1 TiB 40.74 1.07 199         osd.9  
 10     prod  0.90919  1.00000 931 GiB 315 GiB 616 GiB 33.83 0.89  87         osd.10 
-16           2.74347        - 2.7 TiB 1.2 TiB 1.6 TiB 43.07 1.13   -     host node5 
  8     prod  0.91449  0.95619 936 GiB 388 GiB 548 GiB 41.44 1.09 115         osd.8  
 12     prod  0.91449  0.85004 936 GiB 409 GiB 528 GiB 43.63 1.14  94         osd.12 
 16     prod  0.91449  0.80005 936 GiB 413 GiB 523 GiB 44.13 1.16 102         osd.16 
                         TOTAL  15 TiB 5.8 TiB 9.7 TiB 38.15                         
MIN/MAX VAR: 0.54/1.32  STDDEV: 9.97
</pre>

I mean eliminate mix of GiB / TiB in output. Either GiB everywhere or TiB.
