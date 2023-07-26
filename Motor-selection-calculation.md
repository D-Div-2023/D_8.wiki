# Motor selection
mass of the baseplate
volume=l*b*h
      
 35.56*7.62*2

        =541.93cm^3 

mass=density*volume

     1.18*541.93

     =639.48g

mass of the top plate

               volume= l*b*h

                     20.38*11.43*2

                     =465.8cm^3

mass=density*volume

       1.18*465.8

   =549.74g

mass of the sideplates=200g

mass of the brush=100g

mass of the lead screw=200g

total mass=639.48+549.74+200+100+200

         =1.68kg

F=coefficient of friction*m

   0.4*1.48

   =0.672kg

# torque calculation
t=F* fos *r

  1.04 * 0.672*2

  ## 1.39kg/cm

## Hence we are using DC motor with 200rpm

# power calculation
|5v|quantity|current|Total current|
|---|----|----|----|
|Arduino mega 2560|1|400mA|400mA*FOS=400mA*1.5=0.6A|

total current=0.6A
As 0.6A is not available we use 1A.

power=VI

   =5 *0.6=3W

|12v|quantity|current|Total current|
|--|--|---|--|
|DC motor|1|600mA|600mA*FOS=600mA*1.5=0.9A|

total current=0.9A
As 0.9A is not available we use 1A.

power =VI

     =12*0.9

      =10.8W

 
