# Motor selection
mass of the baseplate
volume=l*b*h
      
 35.56*7.62*3.5

        =948.38cm^3 

mass=density*volume

     1.18*948.38

     =1119.08g

mass of the top plate

               volume= l*b*h

                     20.38*11.43*3.5

                     =815.30cm^3

mass=density*volume

       1.18*815.30

   =962.054g

mass of the brush=150g

mass of the rack and pinion

     volume=l*b*h

             38.5*2*1.5

             115.5cm^3

   mass=density*volume

       3.2*115.5

       369.6g

total mass=1119.08+962.054+369.6+150

           2600.734g

         =2.60kg

F=coefficient of friction*m

   0.4*2.60

   =1.04kg

# torque calculation
t=F* fos *r

  1.04 * 1.5*2

  ## 3.12kg/cm

## Hence we are using DC motor with 60 rpm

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

 
