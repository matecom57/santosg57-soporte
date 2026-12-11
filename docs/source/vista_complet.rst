vista_complet
==========================

**jasper**

.. code:: Bash

   jasper
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   7.3T                                              ST8000NM017B-2TJ103
   `-sda1      part   7.3T ext4     /datos/jasper                       
   nvme0n1     disk 476.9G                                              3500 Micron 512GB
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4     /tmp                                
   `-nvme0n1p4 part  14.9G swap     [SWAP]                              
   
   0
**cannabis**

.. code:: Bash

   cannabis
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   3.6T                                              ST4000DM004-2U9104
   `-sda1      part   3.6T ext4     /datos/cannabis2                    
   nvme0n1     disk   3.7T                                              HP SSD FX900 Plus 4TB
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  83.8G ext4     /tmp                                
   |-nvme0n1p4 part  14.9G swap     [SWAP]                              
   `-nvme0n1p5 part   3.5T ext4     /misc/cannabis1                     
                                    /datos/cannabis1                    
   
   0
**claustrum**

.. code:: Bash

   claustrum
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 465.8G                                                 ST500DM002-1BD142
   |-sda1 part   510M vfat     /boot/efi                              
   |-sda2 part  65.2G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sda3 part  18.6G swap     [SWAP]                                 
   `-sda4 part 381.4G ext4     /tmp                                   
   sdb    disk   3.6T                                                 ST4000DM004-2CV104
   `-sdb1 part   3.6T ext4     /misc/claustrum                        
                               /datos/claustrum                       
   sr0    rom   1024M                                                 PLDS DVD-RW DH16AESH
   
   0
**arwen**

.. code:: Bash

   arwen
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   7.3T                                              ST8000NM017B-2TJ103
   `-sda1      part   7.3T ext4     /datos/arwen2                       
   nvme0n1     disk   3.7T                                              XPG MARS 980 BLADE
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4     /tmp                                
   |-nvme0n1p4 part  14.9G swap     [SWAP]                              
   `-nvme0n1p5 part   3.5T ext4     /datos/arwen                        
                                    /datos                              
   
   0
**charcot**

.. code:: Bash

   charcot
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 465.8G                                                 SAMSUNG HD501LJ
   |-sda1 part   510M vfat     /boot/efi                              
   |-sda2 part 111.8G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sda3 part    14G swap     [SWAP]                                 
   `-sda4 part 186.3G ext4     /tmp                                   
   sdb    disk   3.6T                                                 ST4000DM004-2U9104
   `-sdb1 part   3.6T ext4     /datos/charcot                         
   sdc    disk   3.6T                                                 ST4000DM004-2CV104
   `-sdc1 part   3.6T ext4     /datos/charcot2                        
   sdd    disk   1.8T                                                 WDC WD20EZRX-00D8PB0
   `-sdd1 part   1.8T ext4     /datos/charcot3                        
   sr0    rom   1024M                                                 PLDS DVD-RW DH16AFSH
   
   0
**euler**

.. code:: Bash

   euler
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk   3.6T                                                 ST4000DM004-2CV104
   |-sda1 part   509M vfat     /boot/efi                              
   |-sda2 part  46.6G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sda3 part  69.8G ext4     /tmp                                   
   |-sda4 part    14G swap     [SWAP]                                 
   `-sda5 part   3.5T ext4     /misc/euler                            
                               /datos/euler                           
   sr0    rom   1024M                                                 PLDS DVD+/-RW DU-8A5LH
   
   0
**geminis**

.. code:: Bash

   geminis
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda         disk   1.8T                                                 ST2000DM008-2FR102
   `-sda1      part   1.8T ext4     /misc/geminis                          
                                    /datos/geminis                         
   sdb         disk   3.6T                                                 ST4000VN006-3CW104
   `-sdb1      part   3.6T ext4     /misc/geminis2                         
                                    /datos/geminis2                        
   nvme0n1     disk 476.9G                                                 ADATA SX6000PNP
   |-nvme0n1p1 part   510M vfat     /boot/efi                              
   |-nvme0n1p2 part  65.2G ext4     /var/snap/firefox/common/host-hunspell 
   |                                /                                      
   |-nvme0n1p3 part  18.6G swap     [SWAP]                                 
   `-nvme0n1p4 part 392.6G ext4     /tmp                                   
   
   0
**tournoux**

.. code:: Bash

   tournoux
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda    disk 238.5G                                              SanDisk SD8SN8U-256G-1006
   |-sda1 part   510M vfat     /boot/efi                           
   |-sda2 part 111.8G ext4     /                                   
   |-sda3 part  93.1G ext4     /tmp                                
   `-sda4 part  14.9G swap     [SWAP]                              
   sdb    disk   1.8T                                              ST2000DM008-2FR102
   `-sdb1 part   1.8T ext4     /datos/tournoux                     
   sdc    disk   3.6T                                              ST4000VN006-3CW104
   `-sdc1 part   3.6T ext4     /datos/tournoux2                    
   
   0
**moca**

.. code:: Bash

   moca
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda         disk   7.3T                                                 ST8000DM004-2U9188
   `-sda1      part   7.3T ext4     /misc/moca2                            
                                    /datos/moca2                           
   nvme0n1     disk   1.9T                                                 XPG GAMMIX S60
   |-nvme0n1p1 part   510M vfat     /boot/efi                              
   |-nvme0n1p2 part  93.1G ext4     /var/snap/firefox/common/host-hunspell 
   |                                /                                      
   |-nvme0n1p3 part  93.1G ext4     /tmp                                   
   |-nvme0n1p4 part  14.9G swap     [SWAP]                                 
   `-nvme0n1p5 part   1.7T ext4     /misc/moca1                            
                                    /datos/moca1                           
   
   0
**fourier**

.. code:: Bash

   fourier
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda         disk   1.8T                                                 WDC WD2002FAEX-007BA0
   `-sda1      part   1.8T ext4     /datos/fourier2                        
   sdb         disk 931.5G                                                 ST1000DM003-1CH162
   `-sdb1      part 931.5G ext4     /datos/fourier                         
   sr0         rom   1024M                                                 hp HLDS DVDRW GUD1N
   nvme0n1     disk 476.9G                                                 WDC PC SN520 SDAPNUW-512G-1006
   |-nvme0n1p1 part   512M vfat     /boot/efi                              
   `-nvme0n1p2 part 476.4G ext4     /var/snap/firefox/common/host-hunspell 
                                    /                                      
   
   0
**penfield**

.. code:: Bash

   penfield
   NAME   TYPE   SIZE FSTYPE          MOUNTPOINTS                            MODEL
   sda    disk 223.6G                                                        KINGSTON SHFS37A240G
   |-sda1 part    47M vfat            /boot/efi                              
   |-sda2 part  69.8G ext4            /var/snap/firefox/common/host-hunspell 
   |                                  /srv/sftpjail/files                    
   |                                  /                                      
   |-sda3 part  14.9G swap            [SWAP]                                 
   `-sda4 part 138.8G ext4            /tmp                                   
   sdb    disk  29.8G isw_raid_member                                        SAMSUNG SSD CM851 mSATA 32GB
   sr0    rom   1024M                                                        HL-DT-ST DVDRW/BDROM CH30N
   
   0
**lauterbur**

.. code:: Bash

   lauterbur
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda    disk   5.5T                                              ST6000VN001-2BB186
   `-sda1 part   5.5T ext4     /misc/lauterbur2                    
                               /datos/lauterbur2                   
   sdb    disk 223.6G                                              KINGSTON SA400S37240G
   |-sdb1 part   953M vfat     /boot/efi                           
   |-sdb2 part  14.9G swap     [SWAP]                              
   |-sdb3 part 119.2G ext4     /                                   
   `-sdb4 part  88.5G ext4     /tmp                                
   
   0
**tanner**

.. code:: Bash

   
   0
**tesla**

.. code:: Bash

   tesla
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk   9.1T ext4     /datos/tesla1                          WDC WD101EFBX-68B0AN0
   sdb    disk   9.1T ext4     /datos/tesla2                          WDC WD101EFBX-68B0AN0
   sdc    disk   9.1T ext4     /datos/tesla3                          WDC WD101EFBX-68B0AN0
   sdd    disk 223.6G                                                 KINGSTON SA400S37240G
   |-sdd1 part   121M vfat     /boot/efi                              
   |-sdd2 part 115.5G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sdd3 part    14G swap     [SWAP]                                 
   `-sdd4 part    94G ext4     /tmp                                   
   
   0
**sesamo**

.. code:: Bash

   
   0
**rhesus**

.. code:: Bash

   rhesus
   NAME    TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda     disk   1.8T                                                 ST2000DM001-1CH164
   |-sda1  part   500M vfat     /boot/efi                              
   |-sda2  part    40M vfat                                            
   |-sda3  part   128M                                                 
   |-sda4  part   490M ntfs                                            
   |-sda5  part 297.8G ntfs                                            
   |-sda6  part   450M ntfs                                            
   |-sda7  part    48M vfat                                            
   |-sda8  part  15.8G swap     [SWAP]                                 
   |-sda9  part 111.8G ext4                                            
   |-sda10 part   1.4T ext4     /misc/rhesus                           
   |                            /datos/rhesus                          
   `-sda11 part  12.2G ntfs                                            
   sdb     disk 223.6G                                                 KINGSTON SH103S3240G
   |-sdb1  part   510M vfat                                            
   |-sdb2  part  69.8G ext4     /                                      
   |-sdb3  part  14.9G swap     [SWAP]                                 
   `-sdb4  part 138.3G ext4     /tmp                                   
   sdc     disk     0B                                                 Compact Flash
   sdd     disk     0B                                                 SM/xD-Picture
   sde     disk     0B                                                 SD/MMC
   sdf     disk     0B                                                 M.S./M.S.Pro/HG
   sr0     rom      2K                                                 HL-DT-ST DVD+/-RW GHA2N
   
   0
**mansfield**

.. code:: Bash

   mansfield
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                                  MODEL
   sda    disk 119.2G                                                       M4-CT128M4SSD2
   |-sda1 part    48M vfat     /boot/efi                                    
   |-sda2 part  65.2G ext4     /var/snap/firefox/common/host-hunspell       
   |                           /                                            
   `-sda3 part    54G ext4     /tmp                                         
   sdb    disk   1.8T                                                       ST2000DM001-1CH164
   |-sdb1 part    19G swap     [SWAP]                                       
   `-sdb2 part   1.8T ext4     /run/timeshift/backup                        
                               /datos/disco2                                
   sdc    disk   7.3T                                                       ST8000NT001-3LZ101
   `-sdc1 part   7.3T ext4     /datos/arqmconcha                            
   sdd    disk   2.7T                                                       WDC WD30EZRX-00D8PB0
   `-sdd1 part   2.7T ext4     /misc/mansfield2                             
                               /srv/jail/invitado/data                      
                               /datos/mansfield2                            
   sde    disk   3.6T ext4     /misc/mansfield                              WDC WD40PURZ-85AKKY0
                               /datos/mansfield                             
   sdf    disk     0B                                                       Compact Flash
   sdg    disk     0B                                                       SM/xD-Picture
   sdh    disk     0B                                                       SD/MMC
   sdi    disk     0B                                                       M.S./M.S.Pro/HG
   
   0
**gauss**

.. code:: Bash

   gauss
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   1.8T                                              WDC WD2005FBYZ-01YCBB2
   `-sda1      part   1.8T ext4     /datos/gauss                        
   sdb         disk   9.1T                                              WDC WD101EFBX-68B0AN0
   `-sdb1      part   9.1T ext4     /datos/gauss2                       
   nvme0n1     disk 476.9G                                              3500 Micron 512GB
   |-nvme0n1p1 part    94M vfat                                         
   |-nvme0n1p2 part    95M vfat     /boot/efi                           
   |-nvme0n1p3 part  29.8G swap     [SWAP]                              
   |-nvme0n1p4 part 279.4G ext4     /                                   
   `-nvme0n1p5 part 167.6G ext4     /tmp                                
   
   0
**hahn**

.. code:: Bash

   hahn
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 223.6G                                                 KINGSTON SA400S37240G
   |-sda1 part    47M vfat     /boot/efi                              
   |-sda2 part  69.8G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sda3 part  14.9G swap     [SWAP]                                 
   `-sda4 part 138.8G ext4     /tmp                                   
   sdb    disk   3.6T                                                 Samsung SSD 870 QVO 4TB
   `-sdb1 part   3.6T xfs      /mnt/SSD1                              
   sdc    disk   3.6T                                                 Samsung SSD 870 QVO 4TB
   `-sdc1 part   3.6T xfs      /home/inb                              
                               /export/inbssd                         
                               /mnt/SSD0                              
   sdd    disk     0B                                                 Compact Flash
   sde    disk     0B                                                 SM/xD-Picture
   sdf    disk     0B                                                 SD/MMC
   sdg    disk     0B                                                 M.S./M.S.Pro/HG
   
   0
**carr**

.. code:: Bash

   carr
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                  MODEL
   nvme0n1     disk 953.9G                                       Predator SSD GM7 1TB
   |-nvme0n1p1 part     1G vfat     /boot/efi                    
   |-nvme0n1p2 part   256G ext4     /                            
   |-nvme0n1p3 part    32G swap     [SWAP]                       
   `-nvme0n1p4 part 664.8G ext4     /tmp                         
   
   0
**sherrington**

.. code:: Bash

   
   0
**damadian**

.. code:: Bash

   damadian
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 447.1G                                                 KINGSTON SA400S37480G
   |-sda1 part   243M vfat     /boot/efi                              
   |-sda2 part   149G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sda3 part  14.9G swap     [SWAP]                                 
   `-sda4 part   283G ext4     /tmp                                   
   sdb    disk   3.6T                                                 ST4000DM004-2U9104
   `-sdb1 part   3.6T ext4     /datos/damadian                        
   
   0
**ernst**

.. code:: Bash

   ernst
   NAME   TYPE   SIZE FSTYPE          MOUNTPOINTS                            MODEL
   sda    disk 223.6G                                                        KINGSTON SHFS37A240G
   |-sda1 part    47M vfat            /boot/efi                              
   |-sda2 part  69.8G ext4            /var/snap/firefox/common/host-hunspell 
   |                                  /                                      
   |-sda3 part  14.9G swap            [SWAP]                                 
   `-sda4 part 138.8G ext4            /tmp                                   
   sdb    disk   3.6T                                                        WDC WD40PURZ-85AKKY0
   `-sdb1 part   3.6T ext4            /misc/ernst2                           
                                      /datos/ernst2                          
   sdc    disk   1.8T                                                        ST2000DM001-1ER164
   |-sdc1 part    61G swap            [SWAP]                                 
   `-sdc2 part   1.8T ext4            /datos/ernst                           
   sdd    disk  29.8G isw_raid_member                                        SAMSUNG SSD CM851 mSATA 32GB
   sde    disk     0B                                                        Compact Flash
   sdf    disk     0B                                                        SM/xD-Picture
   sdg    disk     0B                                                        SD/MMC
   sdh    disk     0B                                                        M.S./M.S.Pro/HG
   sr0    rom    512M                                                        HL-DT-ST DVDRW/BDROM CH30N
   
   0
**nyquist**

.. code:: Bash

   nyquist
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda         disk   2.7T                                                 WDC WD30EZRX-00DC0B0
   `-sda1      part   2.7T ext4     /datos/nyquist2                        
   sdb         disk   3.6T ext4     /misc/nyquist                          WDC WD40PURZ-85AKKY0
                                    /datos/nyquist                         
   nvme0n1     disk 476.9G                                                 ADATA FALCON
   |-nvme0n1p1 part   510M vfat     /boot/efi                              
   |-nvme0n1p2 part 119.2G ext4     /var/snap/firefox/common/host-hunspell 
   |                                /                                      
   |-nvme0n1p3 part  29.8G swap     [SWAP]                                 
   `-nvme0n1p4 part 327.4G ext4     /tmp                                   
   
   0
**vogt**

.. code:: Bash

   vogt
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                                                MODEL
   sda         disk  29.3G iso9660                                                             USB DISK 3.0
   |-sda1      part   2.7G iso9660  /run/media/yesseniagarciar/Ubuntu-Server 26.04.1 LTS amd64 
   |-sda2      part     5M vfat                                                                
   |-sda3      part   300K                                                                     
   `-sda4      part  26.6G ext4     /run/media/leovazquez/writable                             
   sdb         disk  14.4G                                                                     DataTraveler 2.0
   `-sdb1      part  14.4G vfat     /run/media/yesseniagarciar/CIDATA                          
   nvme0n1     disk 953.9G                                                                     XPG MARS 980 PRO
   |-nvme0n1p1 part     1G vfat     /boot/efi                                                  
   |-nvme0n1p2 part    80G ext4     /                                                          
   |-nvme0n1p3 part    32G swap     [SWAP]                                                     
   `-nvme0n1p4 part 840.9G ext4     /tmp                                                       
   
   0
**larmor**

.. code:: Bash

   larmor
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 931.5G                                                 WD Blue SA510 2.5 1000GB
   |-sda1 part   243M vfat     /boot/efi                              
   |-sda2 part 119.2G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sda3 part  29.8G swap     [SWAP]                                 
   |-sda4 part   298G ext4     /tmp                                   
   `-sda5 part 484.2G ext4     /misc/larmor2                          
                               /datos/larmor2                         
   sdb    disk   5.5T                                                 ST6000VN001-2BB186
   `-sdb1 part   5.5T ext4     /misc/larmor                           
                               /datos/larmor                          
   
   0
**cajal**

.. code:: Bash

   cajal
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 931.5G                                                 ST1000DM010-2EP102
   `-sda1 part 931.5G ext4     /datos/cajal                           
   sdb    disk 447.1G                                                 WD Green 2.5 480GB
   |-sdb1 part   510M vfat     /boot/efi                              
   |-sdb2 part  93.1G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sdb3 part 111.8G ext4     /tmp                                   
   `-sdb4 part  14.9G swap     [SWAP]                                 
   sr0    rom  240.8M iso9660  /media/mirel/251103_1239               HL-DT-ST DVD+/-RW GU90N
   
   0
**goddard**

.. code:: Bash

   goddard
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda         disk 931.5G                                                 ST1000DM014-2UB10D
   `-sda1      part 931.5G ext4     /misc/goddard                          
                                    /datos/goddard                         
   sdb         disk   3.6T                                                 BUP BL
   |-sdb1      part   128M                                                 
   `-sdb2      part   3.6T ntfs     /media/hluna/Seagate Backup Plus Drive 
   nvme0n1     disk 476.9G                                                 PM9C1a Samsung 512GB
   |-nvme0n1p1 part   510M vfat     /boot/efi                              
   |-nvme0n1p2 part 111.8G ext4     /                                      
   |-nvme0n1p3 part  93.1G ext4     /tmp                                   
   `-nvme0n1p4 part  14.9G swap     [SWAP]                                 
   
   0
**faraday**

.. code:: Bash

   faraday
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   5.5T                                              WDC WD6001FFWX-68Z39N0
   |-sda1      part    16M                                              
   `-sda2      part   5.5T ext4     /datos/faraday2                     
   sdb         disk   1.8T                                              ST2000DM001-1ER164
   |-sdb1      part   1.8T ext4     /misc/faraday                       
   |                                /datos/faraday                      
   |-sdb2      part     1K                                              
   `-sdb5      part    20G swap                                         
   nvme0n1     disk 476.9G                                              3500 Micron 512GB
   |-nvme0n1p1 part    94M vfat                                         
   |-nvme0n1p2 part    95M vfat     /boot/efi                           
   |-nvme0n1p3 part  30.5G swap     [SWAP]                              
   |-nvme0n1p4 part 286.1G ext4     /                                   
   `-nvme0n1p5 part 160.1G ext4     /tmp                                
   
   0
**maxwell**

.. code:: Bash

   maxwell
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   1.8T                                              ST2000DM001-1ER164
   |-sda1      part    61G swap                                         
   `-sda2      part   1.8T ext4     /misc/maxwell                       
                                    /datos/maxwell                      
   sdb         disk   1.8T                                              WDC WD2005FBYZ-01YCBB2
   `-sdb1      part   1.8T ext4     /misc/maxwell2                      
                                    /datos/maxwell2                     
   sdc         disk   3.7T                                              HS-SSD-WAVE(S) 4096G
   `-sdc1      part   3.7T xfs      /mnt/home.bak                       
   nvme0n1     disk 476.9G                                              3500 Micron 512GB
   |-nvme0n1p1 part    94M vfat                                         
   |-nvme0n1p2 part    95M vfat     /boot/efi                           
   |-nvme0n1p3 part  30.5G swap     [SWAP]                              
   |-nvme0n1p4 part 286.1G ext4     /                                   
   `-nvme0n1p5 part 160.1G ext4     /tmp                                
   
   0
**copula**

.. code:: Bash

   copula
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 223.6G                                                 KINGSTON SV300S37A240G
   |-sda1 part   508M vfat     /boot/efi                              
   |-sda2 part  74.5G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sda3 part  18.6G swap     [SWAP]                                 
   `-sda4 part 121.1G ext4     /tmp                                   
   sdb    disk   7.3T                                                 ST8000DM004-2U9188
   `-sdb1 part   7.3T ext4     /datos/copula                          
   sr0    rom   1024M                                                 hp TSST DVDRW SU-208HB
   
   0
**copula2**

.. code:: Bash

   copula2
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 223.6G                                                 KINGSTON SV300S37A240G
   |-sda1 part   510M vfat     /boot/efi                              
   |-sda2 part  65.2G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sda3 part  18.6G swap     [SWAP]                                 
   `-sda4 part 139.3G ext4     /tmp                                   
   sdb    disk   7.3T                                                 ST8000DM004-2U9188
   `-sdb1 part   7.3T ext4     /datos/copula2                         
   
   0
**fmenaj**

.. code:: Bash

   fmenaj
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda         disk   5.5T                                                 WDC WD64PURZ-74BWUY0
   `-sda1      part   5.5T ext4     /misc/fmenaj                           
                                    /datos/fmenaj                          
   nvme0n1     disk 931.5G                                                 KINGSTON SNV3S1000G
   |-nvme0n1p1 part   510M vfat     /boot/efi                              
   |-nvme0n1p2 part 111.8G ext4     /var/snap/firefox/common/host-hunspell 
   |                                /                                      
   |-nvme0n1p3 part  93.1G ext4     /tmp                                   
   `-nvme0n1p4 part  14.9G swap     [SWAP]                                 
   
   0
**giora**

.. code:: Bash

   giora
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk   7.3T                                                 ST8000DM004-2U9188
   `-sda1 part   7.3T ext4     /misc/giora                            
                               /datos/giora                           
   sdb    disk   1.8T                                                 WDC WD20EZRZ-00Z5HB0
   `-sdb1 part   1.8T ext4     /misc/giora2                           
                               /datos/giora2                          
   sdc    disk 223.6G                                                 KINGSTON SV300S37A240G
   |-sdc1 part   510M vfat     /boot/efi                              
   |-sdc2 part  74.5G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sdc3 part  93.1G ext4     /tmp                                   
   `-sdc4 part  18.6G swap     [SWAP]                                 
   sr0    rom   1024M                                                 hp TSST DVDRW SU-208HB
   
   0
**austin**

.. code:: Bash

   austin
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk   7.3T                                                 ST8000DM004-2U9188
   `-sda1 part   7.3T ext4     /misc/austin                           
                               /datos/austin                          
   sdb    disk 223.6G                                                 KINGSTON SV300S37A240G
   |-sdb1 part    47M vfat     /boot/efi                              
   |-sdb2 part  69.8G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sdb3 part  14.9G swap     [SWAP]                                 
   `-sdb4 part 138.8G ext4     /tmp                                   
   sr0    rom   1024M                                                 hp TSST DVDRW SU-208HB
   
   0
**tezca**

.. code:: Bash

   tezca
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk   1.8T                                                 ST2000DM001-1ER164
   `-sda1 part   1.8T ext4     /datos/tezca2                          
   sdb    disk   7.3T                                                 ST8000DM004-2U9188
   `-sdb1 part   7.3T ext4     /misc/tezca                            
                               /datos/tezca                           
   sdc    disk 223.6G                                                 KINGSTON SA400S37240G
   |-sdc1 part   510M vfat     /boot/efi                              
   |-sdc2 part  93.1G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sdc3 part  83.8G ext4     /tmp                                   
   `-sdc4 part    14G swap     [SWAP]                                 
   sr0    rom   1024M                                                 HL-DT-ST DVD+/-RW GHB0N
   
   0
**tlaloc**

.. code:: Bash

   tlaloc
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   7.3T                                              ST8000DM004-2U9188
   `-sda1      part   7.3T ext4     /datos/tlaloc                       
   nvme0n1     disk 476.9G                                              3500 Micron 512GB
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4                                         
   `-nvme0n1p4 part  14.9G swap     [SWAP]                              
   
   0
**coatl**

.. code:: Bash

   coatl
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda    disk 931.5G                                              APPLE HDD HTS541010A9E662
   |-sda1 part   510M vfat     /boot/efi                           
   |-sda2 part  93.1G ext4     /                                   
   |-sda3 part  46.6G ext4     /tmp                                
   |-sda4 part    14G swap     [SWAP]                              
   `-sda5 part 777.3G ext4     /datos                              
   
   0
**quetzal**

.. code:: Bash

   
   0
**ridelim**

.. code:: Bash

   ridelim
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda    disk 931.5G                                              HGST HTS721010A9E630
   `-sda1 part 931.5G ext4     /datos/ridelim                      
   sdb    disk 447.1G                                              WD Green 2.5 480GB
   |-sdb1 part   510M vfat     /boot/efi                           
   |-sdb2 part 111.8G ext4     /                                   
   |-sdb3 part  83.8G ext4     /tmp                                
   `-sdb4 part  14.9G swap     [SWAP]                              
   sr0    rom   1024M                                              HL-DT-ST DVD-ROM DU90N
   
   0
**milagros**

.. code:: Bash

   milagros
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   3.6T                                              ST4000DM004-2U9104
   `-sda1      part   3.6T ext4     /misc/milagros                      
                                    /datos/milagros                     
   sr0         rom   1024M                                              hp HLDS DVDRW GUD1N
   nvme0n1     disk   3.7T                                              KINGSTON SFYR2S4T0
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4     /tmp                                
   |-nvme0n1p4 part  14.9G swap     [SWAP]                              
   `-nvme0n1p5 part   3.5T ext4     /datos                              
   nvme1n1     disk   3.7T                                              KINGSTON SFYR2S4T0
   `-nvme1n1p1 part   3.7T ext4     /misc/milagros2                     
                                    /datos/milagros2                    
   
   0
**esperanza**

.. code:: Bash

   esperanza
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   nvme0n1     disk 953.9G                                              SAMSUNG MZVL81T0HFLB-00BH1
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4     /tmp                                
   |-nvme0n1p4 part  29.8G swap     [SWAP]                              
   `-nvme0n1p5 part 718.7G ext4     /misc/esperanza                     
                                    /datos/esperanza                    
                                    /datos                              
   
   0
**purcell**

.. code:: Bash

   purcell
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 698.6G                                                 WDC WD7501AAES-75W7A0
   `-sda1 part 698.6G ext4     /datos/purcell                         
   sdb    disk 223.6G                                                 KINGSTON SA400S37240G
   |-sdb1 part   142M vfat     /boot/efi                              
   |-sdb2 part     1K                                                 
   |-sdb5 part 139.7G ext4     /var/snap/firefox/common/host-hunspell 
   |                           /                                      
   |-sdb6 part  14.9G swap     [SWAP]                                 
   `-sdb7 part  68.8G ext4     /tmp                                   
   sdc    disk     0B                                                 Compact Flash
   sdd    disk     0B                                                 SM/xD-Picture
   sde    disk     0B                                                 SD/MMC
   sdf    disk     0B                                                 M.S./M.S.Pro/HG
   sr0    rom   1024M                                                 TSSTcorp DVD+/-RW SH-216DB
   
   0
**ogawa**

.. code:: Bash

   ogawa
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda    disk 447.1G                                                 SSDSC2KG480G8R
   |-sda1 part   512M vfat     /boot/efi                              
   `-sda2 part 446.6G ext4     /var/snap/firefox/common/host-hunspell 
                               /                                      
   sdb    disk 447.1G ext4     /datos/ogawa                           SSDSC2KG480G8R
   sdc    disk 476.9G                                                 Micron 1300 SATA 512GB
   `-sdc1 part 476.9G ext4     /datos/ogawa3                          
   sdd    disk 476.9G                                                 Micron 1300 SATA 512GB
   `-sdd1 part 476.9G ext4     /datos/ogawa2                          
   
   0
**opuntia**

.. code:: Bash

   opuntia
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda         disk  14.6T                                                 TOSHIBA MG09ACA16TE
   `-sda1      part  14.6T ext4     /datos/opuntia2                        
   sr0         rom   1024M                                                 HL-DT-ST DVD+/-RW GU90N
   nvme0n1     disk   1.9T                                                 3500 Micron 2048GB
   |-nvme0n1p1 part   510M vfat     /boot/efi                              
   |-nvme0n1p2 part  93.1G ext4     /var/snap/firefox/common/host-hunspell 
   |                                /                                      
   |-nvme0n1p3 part  83.8G ext4     /tmp                                   
   |-nvme0n1p4 part  14.9G swap     [SWAP]                                 
   `-nvme0n1p5 part   1.7T ext4     /datos/opuntia                         
   
   0
**echinopsis**

.. code:: Bash

   echinopsis
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                            MODEL
   sda         disk   7.3T                                                 ST8000DM004-2U9188
   `-sda1      part   7.3T ext4     /datos/echinopsis2                     
   sdb         disk  14.6T                                                 TOSHIBA MG09ACA16TE
   |-sdb1      part   3.6T xfs      /mnt/gluster                           
   `-sdb2      part  10.9T ext4     /datos/echinopsis3                     
   nvme0n1     disk 931.5G                                                 KINGSTON SFYRS1000G
   |-nvme0n1p1 part   510M vfat     /boot/efi                              
   |-nvme0n1p2 part  93.1G ext4     /var/snap/firefox/common/host-hunspell 
   |                                /                                      
   |-nvme0n1p3 part  83.8G ext4     /tmp                                   
   |-nvme0n1p4 part  14.9G swap     [SWAP]                                 
   `-nvme0n1p5 part 739.2G ext4     /datos/echinopsis1                     
   
   0
**echinocactus**

.. code:: Bash

   echinocactus
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   7.3T                                              ST8000DM004-2U9188
   `-sda1      part   7.3T ext4     /misc/echinocactus                  
                                    /datos/echinocactus                 
   nvme0n1     disk 931.5G                                              KINGSTON SFYRS1000G
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4     /tmp                                
   `-nvme0n1p4 part  14.9G swap     [SWAP]                              
   
   0
**tamesis**

.. code:: Bash

   tamesis
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   7.3T                                              ST8000DM004-2U9188
   `-sda1      part   7.3T ext4     /datos/tamesis2                     
   nvme0n1     disk 931.5G                                              KINGSTON SFYRS1000G
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4     /tmp                                
   |-nvme0n1p4 part    14G swap     [SWAP]                              
   `-nvme0n1p5 part 712.2G ext4     /datos/tamesis                      
                                    /datos                              
   
   0
**pendle**

.. code:: Bash

   pendle
   NAME   TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda    disk   1.8T                                              WDC WD2005FBYZ-01YCBB2
   `-sda1 part   1.8T ext4     /datos/pendle                       
   sdb    disk 223.6G                                              KINGSTON SA400S37240G
   |-sdb1 part   510M vfat     /boot/efi                           
   |-sdb2 part 111.8G ext4     /                                   
   |-sdb3 part  93.1G ext4     /tmp                                
   `-sdb4 part  18.2G swap     [SWAP]                              
   
   0
**hanger**

.. code:: Bash

   hanger
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   5.5T                                              WDC WD60EFPX-68C5ZN0
   `-sda1      part   5.5T ext4     /misc/hanger2                       
                                    /datos/hanger2                      
   nvme0n1     disk 931.5G                                              KINGSTON SNV2S1000G
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  83.8G ext4     /tmp                                
   |-nvme0n1p4 part  14.9G swap     [SWAP]                              
   `-nvme0n1p5 part 720.5G ext4     /datos                              
   
   0
**decker**

.. code:: Bash

   decker
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   5.5T                                              WDC WD60EFPX-68C5ZN0
   `-sda1      part   5.5T ext4     /datos/decker2                      
   nvme0n1     disk 931.5G                                              KINGSTON SNV2S1000G
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4     /tmp                                
   |-nvme0n1p4 part  14.9G swap     [SWAP]                              
   `-nvme0n1p5 part 711.2G ext4     /datos/decker1                      
   
   0
**dorrance**

.. code:: Bash

   dorrance
   NAME        TYPE   SIZE FSTYPE   MOUNTPOINTS                         MODEL
   sda         disk   5.5T                                              WDC WD60EFPX-68C5ZN0
   `-sda1      part   5.5T ext4     /datos/dorrance2                    
   nvme0n1     disk 931.5G                                              KINGSTON SNV2S1000G
   |-nvme0n1p1 part   510M vfat     /boot/efi                           
   |-nvme0n1p2 part 111.8G ext4     /                                   
   |-nvme0n1p3 part  93.1G ext4     /tmp                                
   |-nvme0n1p4 part  14.9G swap     [SWAP]                              
   `-nvme0n1p5 part 711.2G ext4     /datos                              
   
   0
