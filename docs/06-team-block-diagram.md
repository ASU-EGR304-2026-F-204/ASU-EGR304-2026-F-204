---
title: Team Block Diagram
---

![Block Diagram](./image/Team_Block.png)
*Figure 1. Our block diagram.*

Below are an image and a video of all of our team's boards communicating with each other successfully.

![Final Project Photo](./image/Final_Project.webp)

<video width="100%" controls>
  <source src="./image/demo.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

Our block diagram was generated with draw.io. The draw.io files for our block diagram can be found [here](./image/Team_Block.zip).

Our communication protocol was centered around Christian's board, since he was designated as the master communicator. The goal with our communication 
was to have Connor's board transmit its amplified laser reading as an analog signal to Christian's board, where Christian's board would process the signal 
to obtain heart rate and then communicate that information to Alessandro and Jaxon's boards. Christian's board would send high signals corresponding to a heart 
beat, which Alessandro's board could use to display on the LCD, and which Jaxon's board could use to beep in time with the user's heartbeat.

Unfortunately, Connor's board was unable to get a meaningful heart rate signal from its sensor, and Jaxon's board couldn't produce sound, so we had to slightly modify our communication. Connor's board instead sent an artificially generated analog signal, and when it reached a certain threshold (2V), Christian's board would send a high signal to Alessandro and Jaxon's boards, which would acknowledge the receipt of data with an LED indicator.

This helped us meet our product requirements because we were able to provide a simple and easy-to-read display of information, indicating pulses that would 
be heartbeats. The simplicity of the communication allows it to be extremely low-latency, improving the user experience, and the versatility of simple digital and analog signals allows us to be able to change the communication to accomodate different user preferences.




