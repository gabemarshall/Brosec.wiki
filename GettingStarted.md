Getting Started
===============

If this your first time using Brosec, first let me say thank you for taking your time to check it out. Don't hesitate to ask questions (I'm always looking for feedback on how to make Brosec more user friendly).

The first thing you want to do upon running Brosec, is set your Brosec variables. These variables are used in various payloads and can be changed at any time. Start Brosec by running ```bros``` and then enter the command ```config```

You should now see the following.

![](https://i.imgur.com/l3F9twY.png)

As you can see, there are 6 main configuration variables, and none of them are currently set.

To understand the purpose of the variables, lets go through an example. One of Brosec's popular use cases is to quickly generate reverse shells on the fly. Let's say we want to generate a python reverse shell -- which can be accessed via option <strong> #5 Miscellaneous</strong>

![](https://i.imgur.com/M2qmz65.png)

Then option <strong>#1 Reverse Shells</strong>

![](http://imgur.com/KNpugqq.png)

Then option <strong>#1 Reverse Shell Python</strong>
![](http://imgur.com/KF1jSB0.png)

*** Protip: Instead of going through the menu system, this payload could also be accessed from the command line. Ex: ```bros 511``` ***

At this point you see there are three variables: <b>LHOST</b>, <b>LPORT</b>, and <b>PROMPT</b>. <b>PROMPT</b> is a special variable that simply means to prompt for user input (in this case the shell type to use). If you recall from earlier, we still have not set any variables and in this case we need a <b>LHOST</b> and <b>LPORT</b> for our shell to connect back to.

No worries, these can be set either from the command line (Ex: ```bros set lhost 192.168.0.100```) or from the current screen by entering ```set lhost 192.168.0.100```

Watch the following video to see a summary of these steps.

[![asciicast](https://asciinema.org/a/8tp2u3real49ev3er0qyu82x9.png)](https://asciinema.org/a/8tp2u3real49ev3er0qyu82x9)
