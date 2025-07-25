# Inputs

# First Excited State 12C Coupled

4He+12C                                                                    
NAMELIST
 &FRESCO  hcm=0.020 rmatch=25.000 rintp=0.02
     hnl=0.060 
     jtmin=0.0 jtmax=6.0 absend=-1.0000 dry=F 
     thmin=2.00 thmax=180.00 thinc=0.50 koords=0 kqmax=0 
!     cutl=2.0 cutr=0.00 cutc=0.0
     cutl=-2.
     ips=0.00001  it0=0 iter=-1 fatal=T iblock=2 pade=1 nosol=F psiren=T
     chans=1 xstabl=1 pel=1 exl=1  bpm=2 smats=4 kfus=1 nfus=9
     elab(1:3)=  1.  12. nlab(1:3)= 600 0 0   fatal=F/
!     elab = 20.1 /

 &PARTITION namep='4He' massp= 4.002603 zp=2 nex=2 pwf=T                 
            namet='12C' masst=12. zt=6. qval=0.0000/               
 &STATES jp= 0.0 ptyp= 1 ep=  0.0000  cpot=  1                                  
         jt= 0.0 ptyt= 1 et=  0.0000/  
 &STATES copyp=1
         jt=2.0 bandt=1 et=4.439 cpot=1 /  
 &partition /   ! END OF DEFINING PARTITIONS                                                                                                                    
 &pot kp= 1 type= 0                                                             
      p(1:3)=  4.000 12.0000  0.915 /
 &POT kp=1 type=13 shape=10  p1=1. p2=1. p3=1. p4=1. p7=1.  / 
   &step ib= 1 ia= 2 k=2 str= 6.336    / ! 2+ com g.s. (6.30)                                 
   &step ib= 2 ia= 1 k=2 str= 6.336   /
   &step /
 &pot kp= 1 type= 1 itt=F shape= 9                                              
      p(1:3)=  1.0  0.0  1.000 /
 &POT kp=1 type=13 shape=10  p1= 1. p2= 1. p3= 1. p4= 1. p7=1.  /   
   &step ib= 1 ia= 2 k=2 str= 0.50  / ! 2+ com g.s.                               
   &step ib= 2 ia= 1 k=2 str= 0.50  /   
   &step /
 &pot kp= 1 type= 1 shape=-9 p1=0.  p2=0. p3=1.0 /     ! p2= norma do imaginario 
 &pot kp= 1 type= 1
       p(1:7)=    0.000  0.0000  0.0000 0.0000  0.800  0.300  0.0000 /   ! Imag Interno                   
 &pot /   ! END OF DEFINING POTENTIALS                                          

 &overlap /   ! END OF DEFINING OVERLAPS
 
 &coupling /

# First and Second Excited State 12C Coupled

<img width="878" height="862" alt="Screenshot from 2025-07-24 21-41-00" src="https://github.com/user-attachments/assets/3e536eef-4f44-409d-8c65-db33fbf2de34" />

                                                                                 
