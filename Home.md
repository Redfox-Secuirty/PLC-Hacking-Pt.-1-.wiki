Programmable Logic Controllers (PLCs) are industrial computers used to control different electro-mechanical processes for use in manufacturing, plants, or other automation environments. PLCs can range from small modular devices with tens of inputs and outputs (I/O) in a housing integral with the processor, to large rack-mounted modular devices with a count of thousands of I/O, which are often in networks containing other PLC and SCADA systems. Programmable Logic Controllers help in the functioning of critical infrastructure. They have been widely adopted as high-reliability automation controllers suitable for harsh environments.  

Even though PLCs are used on mission-critical applications such as nuclear power plants, they were not designed with cybersecurity in mind. An example of an ICS attack is [Stuxnet](https://en.wikipedia.org/wiki/Stuxnet), which targeted the nuclear program of Iran. The industrial cybersecurity industry has grown significantly in recent years. More industries are following the Purdue Model for segmenting the Operational Technology (OT) Network from The Informational Technology (IT) Network to improve their cybersecurity posture. More information regarding the Purdue model can be found [here](https://redfoxsec.com/blog/purdue-model-for-ot-security/). 

In our “PLC Hacking” series, we are going to cover different methods of interacting with PLCs, the different protocols which they use, and to demonstrate their inherent lack of security protection. In this particular blog, we will be looking at setting up the PLC and writing a ladder logic program into it. 

# **Requirements:** 

> * Koyo CLICK C0-10DRE-D PLC and its power supply. Link [here (https://www.automationdirect.com/adc/shopping/catalog/programmable_controllers/click_series_plcs/click_plcs_(stackable_micro_brick)/plc_units/c0-10dre-d).

> * A Windows PC/VM with an ethernet port for configuring the PLC using [CLICK software](https://www.automationdirect.com/clickplcs/free-software/free-click-software).

> * A Kali Linux VirtualBox VM as an attack machine.

> * A TP-LINK smart switch. Link [here](https://www.amazon.com/Port-GB-Easy-Smart-Switch/dp/B00K4DS5KU/?th=1).

> * Ethernet Cables.

> * Electrical wires.

Power up the Programmable Logic Controllers using a 24V 2A DC power supply. Wire up the Windows PC and the PLC to the switch. Also, set the network interface on Kali Linux’s VirtualBox settings to “Bridged Mode”. Then, download and install the free CLICK software on the Windows machine. After installation, we see the following screen on opening the application.

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/581532f5-7be9-4ead-9277-9bef26693c6c)

Click on “Connect to PLC”. We will now be presented with the following screen:

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/a347af2f-3f76-4696-b30b-1d3901caf5b4)

Make sure that the Programmable Logic Controllers , Windows PC, Switch and Linux VM are on the same subnet.
For example, assign the following static IP addresses on a 10.0.1.0/24 subnet. 

> * **Switch:** 10.0.1.1 

> * **PLC:** 10.0.1.10
 
> * **Windows PC:** 10.0.1.20
 
> * **Kali Linux:** 10.0.1.30
 
If the subnet of the PLC does not match, click the “Edit…” button (see screenshot above), and assign the preferred IP. It should look similar to this.

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/a802094f-9e0e-45bd-8fe6-5858fb756e80)

The network settings on our Windows machine are shown below. 

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/62c2e744-6863-441c-b128-03c45ab1ba09)

Kali Linux’s network settings are shown below:

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/6c933fe6-4ae1-45f6-a3fe-fb3efe51475e)

Now, we’ll proceed with connecting to the PLC. 

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/34b3ea25-0fbb-453e-b270-759f7495df3c)

Select “Read the project from the PLC” and press “OK”. This option will read the current project from the PLC if any.

A new project should look similar to the screenshot below. 

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/af715ee3-98a5-4ca6-85f4-8bc4561cfb2a)

> * Now, we’ll be performing a bit of PLC programming using [Ladder logic](https://en.wikipedia.org/wiki/Ladder_logic). We’ll create a simple program that allows us to push buttons and turn on lights. A ladder diagram represents a control program in an electrical wiring framework. The power sources are the vertical lines (ladder), while the control circuits are the horizontal lines (rungs). 

> * The first step is to drag a NO Contact (from the instruction list) to rung number one.

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/aaf75f1d-0905-48ed-bafd-0bc46b2c3e3a)

> * Then, we’ll proceed to select the address by clicking the Address button on the right-hand side, as shown in the following screenshot: 

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/71313dd4-fb4d-40c5-8f7a-fd4746c0bfd8)

> * A dialog box will appear, allowing us to select an address from the list of addresses available on Koyo Click. 

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/06c2f712-988e-4d58-b942-6d2230bcb2b4)

> * Double-click the first address; that is, “X001” and click “OK”.

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/22fef049-4586-479a-85c4-76e2fd289344)

> * So, now that we have an input, we’ll need an output. Drag the Out function under the Coil section of the “Instruction List” menu on the right-hand side of the user interface to the (NOP) location at the end of rung 1, as shown in the following screenshot:

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/304db0bd-dee1-4b17-912d-cdba7b331aea)

> * Once the function locks in, it will create a dialog box, asking the programmer to configure Bit Memory addressing, as shown here:

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/50c7235c-dc38-4ecf-810b-12a100910a19)

> * Click the memory address picker icon; An Address Picker dialog box pops up. The following screenshot shows that the address picker automatically displays the real-world list of output addresses.

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/908a45d6-1aec-4140-818d-7119c9e86a0b)

> * Pick Y001 as the output address for the coil that we placed onto rung 1 and select OK. As shown in the following screenshot, it has auto-populated the Bit Memory Address1 field.

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/a860d04c-8668-4968-92fd-0cb7a3408448)

> * Repeat the steps shown above on rung 2, 3 and 4 with X002-X004 inputs and Y002-Y004 outputs respectively. 

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/4b6cb9a8-ccc7-42e3-86e8-69d9472e22d1)

> * Next, we need to add an END function to tell the program that we have concluded all operations. From the “Instruction List” menu, under the “Program Control” heading, select and drag the END function to the (NOP) location at the end of rung 5, as shown in the following screenshot: 

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/9f9e4407-252f-458b-b81d-1c1c0519c8b3)

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/d5d64d00-f34a-4177-9a9d-44c118fee652)

> * After we add the END function, we’ll check for syntax errors. It’s located under the “Program” tab.

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/88990999-f234-4486-af09-db15c03725be)

> * In the output window, we should see the outcome of the syntax check.  

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/a07c67ae-1e86-4e2b-aa3b-a1456b15fed7)

To write the project to Programmable Logic Controllers , select the “Write Project into Programmable Logic Controllers” option from the PLC menu, as shown in the following screenshot.

**Note:** Change the PLC mode to STOP before writing a project.

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/52ad4f67-d5fa-442f-be10-77e19e981b2d)

> * Continue by clicking OK.
 
> * If everything goes smoothly, we should see a Transfer completed dialog box, as shown here:

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/cf771737-0a5f-4cd2-96b9-a19ec266098e)

> * Next, you will be asked to change the PLC Modes setting from STOP to RUN, as shown here:

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/58fdc9cf-0feb-4992-b5a4-541fb183fe9c)

> * Select OK to put the PLC in RUN mode. 

> * Now that the project has been written to the PLC and the mode has been changed to RUN, we can finally test it out using local inputs X1-X4 as we have previously configured. C1 stands for Common 1. Y1-Y4 are the outputs.  

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/f2e3bf74-0185-414b-99bb-57c945539590)

> * The input voltage for our C0-10DRE-D PLC is 24V DC. Since our power supply is also 24V, we’ll power our inputs from the same terminal. If all the wiring is done correctly, connecting the inputs X1-X4 to our 24V power supply will cause the coil to energize and we should see corresponding red lights on Y1-Y4, as shown here:  

![image](https://github.com/Redfox-Secuirty/PLC-Hacking-Pt.-1-/assets/173128884/985e30e7-a72f-4c58-9874-60781b8df37b)

### **TL;DR**

In this blog, we learned how to setup a connection with the Koyo CLICK PLC and to write a basic ladder logic program. We wired up X1-X4 inputs and observed how outputs Y1-Y4 lights up respective to their inputs. In our [PLC Hacking Part 2](https://redfoxsec.com/blog/plc-hacking-part-2/) blog, we will delve into overriding data and how to interact with the PLC using industrial communication protocols like Modbus TCP and Ethernet/IP. 

## **References:**

> * [Pentesting Industrial Control Systems](https://www.packtpub.com/product/pentesting-industrial-control-systems/9781800202382)

> * [Programmable logic controller](https://en.wikipedia.org/wiki/Programmable_logic_controller)
 
[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/).“

























































































































Programmable Logic Controllers (PLCs) are industrial computers used to control different electro-mechanical processes for use in manufacturing, plants, or other automation environments. PLCs can range from small modular devices with tens of inputs and outputs (I/O) in a housing integral with the processor, to large rack-mounted modular devices with a count of thousands of I/O, which are often in networks containing other PLC and SCADA systems. Programmable Logic Controllers help in the functioning of critical infrastructure. They have been widely adopted as high-reliability automation controllers suitable for harsh environments.  

Even though PLCs are used on mission-critical applications such as nuclear power plants, they were not designed with cybersecurity in mind. An example of an ICS attack is [Stuxnet](https://en.wikipedia.org/wiki/Stuxnet), which targeted the nuclear program of Iran. The industrial cybersecurity industry has grown significantly in recent years. More industries are following the Purdue Model for segmenting the Operational Technology (OT) Network from The Informational Technology (IT) Network to improve their cybersecurity posture. More information regarding the Purdue model can be found [here](https://redfoxsec.com/blog/purdue-model-for-ot-security/). 

In our “PLC Hacking” series, we are going to cover different methods of interacting with PLCs, the different protocols which they use, and to demonstrate their inherent lack of security protection. In this particular blog, we will be looking at setting up the PLC and writing a ladder logic program into it. 

Requirements: 
Koyo CLICK C0-10DRE-D PLC and its power supply. Link [here](https://www.automationdirect.com/adc/shopping/catalog/programmable_controllers/click_series_plcs/click_plcs_(stackable_micro_brick)/plc_units/c0-10dre-d).
A Windows PC/VM with an ethernet port for configuring the PLC using [CLICK software](https://www.automationdirect.com/clickplcs/free-software/free-click-software).
A Kali Linux VirtualBox VM as an attack machine.
A TP-LINK smart switch. Link [here](https://www.amazon.com/Port-GB-Easy-Smart-Switch/dp/B00K4DS5KU/?th=1).
Ethernet Cables.
Electrical wires.
Power up the Programmable Logic Controllers using a 24V 2A DC power supply. Wire up the Windows PC and the PLC to the switch. Also, set the network interface on Kali Linux’s VirtualBox settings to “Bridged Mode”. Then, download and install the free CLICK software on the Windows machine. After installation, we see the following screen on opening the application.