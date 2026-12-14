# Polaroid Alarm Clock
Its basically an alarm clock that looks like a Polaroid camera. 

<img width="518" height="683" alt="image" src="https://github.com/user-attachments/assets/a21463de-4ccc-4435-b90a-ee6773faae43" />


This Polaroid Alarm clock was inspired by the BLARE project from HackClub StarDance. It uses a XIAO ESP32C3, with 4 keys to adjust and set the time on the clock, and a TFT Screen to display the time. It uses Arduino firmware and served as a learning opportunity for custom PCB designing, CAD, and firmware development.



## Parts for Building it

- 1x Seeed XIAO ESP32C3
- 4x MX-Style Keyboard Switches
- 4x White Blank DSA Keycaps
- 1x 2.25in TFT Screen
- 1x 3.3V Piezo Buzzer
- 1x 2.54mm 8 Pin Male Header
- 8x 20cm Female-Female Jumper Wires
- 8x M3x5x4 Heatset Inserts
- 4x M3x8mm Screws
- 4x M3x16mm Screws
- Custom PCB


## PCB
I designed a custom PCB for 4 keys to keep it simple yet functional. I used KiCAD for the schematic and designing. I also customized the PCB a bit because why not.

<img width="650" height="567" alt="Screenshot 2026-11-22 at 4 47 19 PM" src="https://github.com/user-attachments/assets/a7d60d1f-b887-44f8-aed8-b118743ecf0b" />
<img width="645" height="329" alt="Screenshot 2026-12-13 at 10 14 39 PM" src="https://github.com/user-attachments/assets/38d50d0b-326e-4cc6-9bae-137cdf385a81" />
<img width="855" height="431" alt="Screenshot 2026-12-13 at 10 15 01 PM" src="https://github.com/user-attachments/assets/d64f1c93-5753-4ffa-b3bb-c3d915100068" />



## CAD
I used Onshape to design my alarm case. Four of the screws are used to secure my PCB onto the 3D printed case while the other 4 are used to attach the "lid" to the main base. The case is designed to fit the screen in without using screws while also keeping it in place. You can view it at this link: https://cad.onshape.com/documents/8bc36b8268e6fc3fce5d4594/w/2170db22a4aabb67d3123703/e/4aa3237424363af268e7685e?renderMode=0&leftPanel=false&uiState=6b1f6094aacd42f453b78620 


<img width="979" height="900" alt="Pasted 2026-11-22 at 4 37 09 PM" src="https://github.com/user-attachments/assets/195d926b-bec3-4c54-9238-e47826219e18" />

<img width="785" height="519" alt="Screenshot 2026-12-13 at 10 07 02 PM" src="https://github.com/user-attachments/assets/4fadf123-6b27-4ec9-9cf3-39108daaa715" />


## Firmware
The Polaroid Alarm uses Arduino for the firmware. It simply programs four different buttons to do something different
- The first one adds time (hours or minutes)
- The second one subtracts time (hours or minutes)
- The third one changes between hours and minutes
- And the fourth one sets or stops the clock


(btw for this part I did use a bit of Ai to learn how to code it and what everything does because I didn't know how to do it)

## Credits
Thank you to HackClub for basically teaching me how to do this. After following their tutorial I learned how to CAD and designing PCBs as well as code using Arduino. 
