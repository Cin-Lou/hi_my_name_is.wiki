Nowadays everybody wanna talk like they got something to say

But nothing comes out when they move their lips

Just a bunch of gibberish
And the...**OH MY GOD THEY KILLED KENNY!**

Or at least that's what we think you would hear in the example of a cyber-attack on a popular music label (just being funny here *wink*). In this age of technology, training and understanding of cyber-threats, as well as incidents, should be at a all time high. Sadly, it isn't. If anything, cyber-based incidents are at a all time high and the demand on cybersecurity professionals is steadily increasing as the days go by. So how do we prepare for these attacks or incidents? Well no one is perfect, but practice can get us pretty close to it---in comes **STAN**. 

# What in the world is STAN?
STAN, (for Short Term Attack Network), is a wargame/training environment created for practical network compromising and defending. This purple-team style environment allows for two sides to act-out a specified goal and generate a simulated response to help prepare cyber-professionals for the incidents they may face. Be it compromising email servers, unleashing RATs, or even complete retrieval of private information, STAN allows for this training to take place in a controlled sandbox with the group determining the ride. This brings us to the next topic: How does it work?

STAN can be broken into three components:

1. A Red-Team Kali VM (named, STAN)

2. A Blue-Team Kali VM (named, Dre)

3. CBMV kali VM (can-be-made-vulnerable-vm named, Kenny)

These three components act as the center piece of any scenario or live engagements that can take place. Each box also comes equipped with a unique feature to help individualize and improve user experience for additional learning. This makes it so that group training, as well as single person training, can access any box and have all learning tools available for use. This is accomplished through the use of two very important tools: CALDERA and GHOSTS.
 
[CALDERA](https://github.com/mitre/caldera) is a security framework designed for: 

1. > easy, automated adversary emulation via the releasing the of "agents"
1. > Assisting manual red-team attacks
1. > easy, automated friendly/defender emulation via the releasing of "defenders"
1. > Automated, incident response

It is built on the [MITRE ATT&CK framework](https://attack.mitre.org/) and is an active research project at MITRE. As quoted from there GitHub, the framework consists of two components:

> 1. The core system. This is the framework code, consisting of what is available in this repository. Included is an asynchronous command-and-control (C2) 
>    server with a REST API and a web interface.
> 2. Plugins. These repositories expand the core framework capabilities and providing additional functionality. Examples include agents, reporting, 
>    collections of TTPs and more.

This framework becomes not only a excellent tool with the above, but also carries various other training/simulated environments to help focus a students specific needs. Maybe you want to work on your red team tactics? By logging into the STAN box and accessing the red team dashboard in CALDERA, the student can begin various complex or simple attacks either within said box or through the STAN network (with "Kenny" as the target). Maybe you want to improve your defense and focus on some blue? By logging into the Dre box and accessing the blue team dashboard in CALDERA, the student can begin simulating various forms of defense within said box or through the STAN network (with "Kenny" as the objective to protect).

 Caldera Red  |  Caldera Blue
:-----------: | :------------:
![VirtualBox_STAN (Red Caldera)_16_04_2021_16_53_05](https://user-images.githubusercontent.com/72679696/115093914-67215500-9ee1-11eb-9eec-e63ecfb6f1b0.png) | ![VirtualBox_Dre (Blue Caldera)_16_04_2021_17_12_05](https://user-images.githubusercontent.com/72679696/115094000-a485e280-9ee1-11eb-951f-c7832dab8a83.png)


[GHOSTS](https://github.com/cmu-sei/GHOSTS) is a framework created by Carnegie Mellon University (also the creators of picoCTF and various other popular sources of cyber training). As quoted from their GitHub:

> GHOSTS is a framework for highly-complex, realistic non-player character (NPC) orchestration. It essentially realistically mimics the behavior of the different types of people you might encounter on any array of different typical office or enterprise networks. The system makes it possible for cybersecurity experts to test their skills and realistically train to defend real networks with real NPC players operating on those networks doing the things we might expect them to do: Create documents, access systems, browse the web, click, run commands, and so on.

> As a result of the system checks required in order for NPCs to be situationally aware, GHOSTS also does health reporting for all configured clients on a given instance.

By applying this tool to our Kenny box we can generate various forms of traffic to improve our simulated environment. It is through the use of GHOSTS that NPC automation can be achieved and produces "life-like" interactions between the virtual machines in the STAN wargame. This also takes out the need of third party and can act as your defacto "puppet-master" in scenarios. the GHOSTS program is directly linked to a Grafana server so that both teachers and students can watch the traffic in a dashboard setting to fit whatever metrics they maybe interested in.

![VirtualBox_Kenny_16_04_2021_18_04_03](https://user-images.githubusercontent.com/72679696/115094502-6ab5db80-9ee3-11eb-900a-6195dae1ac29.png)

## HOW TO GET STARTED

While all of that sounds interesting, how do we go about starting this wargame? Well first you should visit our [STAN Folder on our Google Drive](https://drive.google.com/drive/u/0/folders/1NdzRrPhoNmkNAqpe3LjFO8I-_JOoy8Ic). From there, download the following VM's, (with their respective links), and setup your network according:

1. [Stan (Caldera Red)](https://drive.google.com/file/d/1zTTGEtmWdoy9Z3xntk7rTi30Drq64562/view?usp=sharing)
1. [Dre (Caldera Blue)](https://drive.google.com/file/d/1XN-eLGffLUL4mmMkCvuAnFpPZ0RkL1GM/view?usp=sharing)
1. [Kenny Box](https://drive.google.com/file/d/1n8dwooQzjO67zjzurVkt5w3RfxgtDRIg/view?usp=sharing)

Once your downloads are completed, properly configure your boxes using your preferred hypervisor and make sure your network settings are setup in a safe manner (don't want anything **_nasty_** getting lose on your network; as a added precaution, grab a VPN server so that way things can be properly separated).

We then need to [login](https://github.com/Cin-Lou/hi_my_name_is/blob/main/login.rtf) to each box. To start up the CALDERA dashboard in either Dre or STAN first check to make sure the docker server is up and running. To do this, type the following command in your terminal:

* `docker --version`

From here, if a version output is given then we know the server is up and running (if not, please visit [useful links](https://github.com/Cin-Lou/hi_my_name_is/blob/main/Useful%20Links) to troubleshoot). Our next command will be the following:

* `sudo docker run -p 7010:7010 -p 7011:7011 -p 7012:7012 -p 8888:8888 caldera:server`

this ensures that all ports are properly configured and a link to the caldera dashboard can be established from the localhost via port 8888. the CALDERA server will run and dump the red and blue team username and password (login using the corresponding information based on your box). You should see an ‘All systems ready’ output message, meaning you can now navigate to firefox and type in the following link: http://localhost:8888/ (or http://127.0.0.1:8888). The CALDERA login screen should appear and as long as you input the information that was dumped your ready to hop into the dashboard.

Finally for Kenny, we want to do the following commands to not only check the GHOSTS docker server, but also ensure that we navigate to and properly execute the program:

1. `docker --version
1.  cd ghosts/
1.  cd ghosts-client-linux-v3.0
1.  dotnet ghosts.client.linux.dll`

GHOSTS should now be up and running on Kenny! You can watch the traffic from either wireshark or starting a firefox session with the Grafana portal ready (or search history if tab is not already open).


Now, If I do say, we're ready for some [fun](https://github.com/Cin-Lou/hi_my_name_is/wiki/PICKING-A-MODE:-SCENARIO-&-RTS)..