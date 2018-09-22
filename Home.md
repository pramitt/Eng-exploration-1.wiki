





           In recent years we have witnessed a drastic influence of robotics in a lot of scientific and technological fields. Robotic technologies are being extensively used in the field of education, entertainment and engineering manufacturing. This paper introduces a robot that has artistic abilities of drawing and writing. The robot is capable to draw sketches similar to how a human perform with greater precision and accuracy. It is a complex and challenging task to assign a robot with the task of performing drawing and writing which requires high degree of innovation and creativity. The drawing robot is designed to work with the help of open source software Inscape and G- code sender. Inscape provides a platform to input the sketches and then convert them into G-code. This robot has the capability to draw sketches in a workspace of area  40 cm x 30 cm. 
        Mechanical parts were designed using CAD tools and printed using 3D printer. The main goal of this research is to develop a drawing robot which can draw complex sketches on a paper. The robot can make significant influence in training and other educational purposes. This robot will not only encourage people to involve in artistic activities but also infuse interest in people to actively participate in robotics and programming.








Information sources searched 
1. YouTube videos
2. Journals


Do It Yourself  Projects
YouTube: https://www.youtube.com/watch?v=0sT3qlGAV_U 
YouTube: https://www.youtube.com/watch?v=LvdohCmuIFs 
YouTube: https://www.youtube.com/watch?v=PBkwgaEli7w 
YouTube: https://www.youtube.com/watch?v=S8YVlR_1hlo 
YouTube: https://www.youtube.com/watch?v=iklcYTPrQy0 
 YouTube: https://www.youtube.com/watch?v=6S0LJIS6e0I 
YouTube: https://www.youtube.com/watch?v=xp7MkqE4xIw 
YouTube: https://www.youtube.com/watch?v=rsgMDhodtPg 
YouTube: https://www.youtube.com/watch?v=bbdQbyff_Sk 
 YouTube: https://www.youtube.com/watch?v=ZKQiiSmmqvc 
YouTube: https://www.youtube.com/watch?v=Dw1vx1gxEks 
YouTube: https://www.youtube.com/watch?v=SLtb2R89Vgw 
YouTube: https://www.youtube.com/watch?v=5492ZjivAQ0 
YouTube: https://www.youtube.com/watch?v=3ohDaX4uxKY 
YouTube: https://www.youtube.com/watch?v=Mru3oaxnteE 
YouTube: https://www.youtube.com/watch?v=ivBUsqw2ZgU 
YouTube: https://www.youtube.com/watch?v=0V4jeeCt4xQ 
YouTube: https://www.youtube.com/watch?v=ivBUsqw2ZgU











Existing solutions to the problem
1.
  
Fig.1  Line-us [1]

A small robot arm that draws with a pen on paper anything you draw on screen. Sketch, share and subscribe to wonderful drawings!
Line-us is a small internet connected robot drawing arm – it mimics your motion with a pen and recreates whatever you draw on screen. Draw with your finger, mouse, stylus or Apple Pencil and follow it in real time as it copies your movements [1]








2.
 
Fig. 2 X Y Plotter Drawing Robot [2] 










3.
 
Fig. 3 mScara [3]


Mascara is a SCARA (Selective Compliance Articulated Robot Arm) driven by stepper motors. If you install a pen on mScara, it can draw pictures on a flat surface. Replacing the pen with a laser diode, it can turn into a desktop laser engraver. [3]





4.
  
Fig.4 Axi draw v3 [4]
The AxiDraw V3 is a simple, modern, and precise pen plotter, capable of writing or drawing on almost any flat surface. It can write with fountain pens, permanent markers, and a variety of other writing implements to handle an endless number of applications. Its unique design features a writing head that extends beyond the machine, making it possible to draw on objects bigger than the machine itself. [4]













Components 
Micro Controller Unit – Arduino Uno
 We are controlling XYZ movement of the robot by Arduino Uno and CNC shield. To facilitate communication of the CNC machine with the G-code sender there is a need to upload the GRBL program 5 International Journal of Pure and Applied Mathematics Special Issue 217 to the Arduino. This is done by adding extra software libraries to Arduino. We have used garble-Core XY-Servo-Master library. Arduino Uno is a Microcontroller based on ATMEGA328P. There are 14 digital pins (I/P, O/P) with 6-PWM output pins and 6 analogy inputs, 16MHZ quartz crystal, power jack, ICSP header, reset button. Arduino Uno is programmed with the Arduino Software IDE. It can be powered by USB or by external power supply. External power supply can be either battery or AC to DC adaptor. Positive and negative terminals of the source can be connected to GND pin and VIN pin of Arduino directly. In Arduino Uno there are ±5v and GND pins in order to take power from Arduino. ATMEGA 328P has 32kb memory. It also has 2kb SRAM and 1kb EEPROM. In addition, there are few pins having special functions like ox(pin0), TX(pin1), external interrupt (pin2 and 3), PWM (pins 3,5,6,9,10,11), SPL (pins 10,11,12,13), Led (pin 13) and TW  I A4 or SDA,A5 or SCL and pin AREF. [5]
 
Fig.5 Aurdino uno [5]





CNC Shield
 CNC Shield is an open source firmware on Arduino which controls 4 stepper drivers using 4 different motor drivers. It is GRBL compatible and has 4-Axis support (2x end stops for each axis).It runs on 12-36v power supply. It runs on Arduino and converts G-code into stepper motor signal. 4.4 Stepper Motor NEMA 17 It is a Phases-2 motor with 200 steps/revolution and 5% step accuracy. Other specifications include shaft load-20,000 hours at 1,000 rpm, Axial 25N push, 65 N pull, IP rating-40, insulation resistance100megohms, 4-wire bipolar stepper has 1.8 degrees per step for smooth moment. 4.5 Servo Motor It can rotate in 180 degrees(90 degrees in each direction) with torque-2.5kg-cm, speed-0.1sec, voltage 4.8 to 6v. In this robot servo helps in lifting pen holder so that we can lift pen whenever drawing on the paper is not needed. [6] 
 
Fig.6 CNC Shield [6]













Stepper Motor 
It is a Phases-2 motor with 200 steps/revolution and 5% step accuracy. Other specifications include shaft load-20,000 hours at 1,000 rpm, Axial 25N push, 65 N pull, IP rating-40, insulation resistance100megohms, 4-wire bipolar stepper has 1.8 degrees per step for smooth moment. [7]
 
Fig.7 Stepper Motor [7]










Servo Motor
 It can rotate in 180 degrees (90 degrees in each direction) with torque-2.5kg-cm, speed-0.1sec, voltage 4.8 to 6v. In this robot servo helps in lifting pen holder so that we can lift pen whenever drawing on the paper is not needed. [8] 
 
Fig.8 servo motor [8]












Table 1.Information collected by various sources
Sl.no	Components or Parts used	Mechanism/working Principle Identified	Links
	Electronics	Mechanical		
1	Arduino Uno
	Micro controller based	
2	CNC shield		http://www.handsontec.com/dataspecs/cnc-3axis-shield.pdf 

3	Servo motor		https://circuitdigest.com/article/servo-motor-basics 

4	Stepper motor		https://embedjournal.com/stepper-motors-introduction-and-working-principle/ 

5	Motion sensor		
6	Pen Holder		




Table 2.Cost Estimation
Components used 	Cost	
Arduino Uno	Rs. 500
CNC shield	Rs. 350
Servo motor	Rs. 185
Stepper motor	Rs. 856
Motion sensor	Rs. 500
Pen Holder	Rs. 10
TOTAL	Rs. 2,500








References ![](https://www.boredpanda.com/line-us-the-little-drawing-robot/?utm_source=google&utm_medium=organic&utm_campaign=organic)
[1]https://www.boredpanda.com/line-us-the-little-drawing-robot/?utm_source=google&utm_medium=organic&utm_campaign=organic
[2] https://makeduino.org/arduino-xy-plotter
[3] https://i.ytimg.com/vi/T0jwdrgVBBc/maxresdefault.jpg
[4]https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQBA-JJWcY7I0RX6XC-C-qUcEQHWCXAAxEEwfPl70LpOUbbfW-c
[5] https://axidraw.com/
[6] https://www.botshop.co.za/product/arduino-cnc-shield-v3/
[7]https://www.omc-stepperonline.com/nema-34-cnc-stepper-motor-707nm-1001ozin-86x86x98mm-8-wires-34hs38-3008s.html
[8]https://www.amazon.in/Robodo-Electronics-Tower-Micro-Servo/dp/B00MTFFAE0
[9] Rajesh Kannan Megalingam, Shreerajesh Raagul, 2018, Design, Implementation and Analysis of a Low Cost Drawing Bot for Educational Purpose, International Journal of Pure and Applied Mathematics Volume 118 No. 16 2018, 213-230
