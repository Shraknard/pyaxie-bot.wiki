# Welcome to the **pyaxie-bot** wiki!

You will find here a step by step guide on how to setup the bot and use it.

## Install

### **1) Start a ubuntu VM or server (AWS, GCP, ... or directly on your machine)**

The bot is made to be used in a linux server but as it is written in Python, you are able to use it on other OS.  
If so, **install_ubuntu.sh** will not work and you'll have to adapt by yourself.  
I recommand to install it on a server rather than on tour personnal machine so it can be active 24/7.  
You can set a little server, no need for 18 core with 42GB RAM.  

Here are some usefull guides for creating linux server :  
[Creating a virtual machine in GCP](https://cloud.google.com/compute/docs/quickstart-linux)  
[Creating a server on AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)  

### **2) Create a discord bot**  

[You can follow this tutorial to create and add a bot to your Discord Server](https://discordpy.readthedocs.io/en/stable/discord.html)  
You also need to give it some autorisation to get the members names and IDs.  
Go to https://discord.com/developers/applications/ -> Select your bot -> got to the "**Bot**" page -> Enable **Presence Intent** and **Server Members Intent**  

### **3) Clone this repository** 

Open a terminal on your linux server and clone the code : `git clone https://github.com/vmercadi/pyaxie-bot`  

### **4) Edit the secret.yaml file**

The **secret.yaml** file contain all the configuration needed for the bot to interact with your scholars accounts.  
The `discord_token` field is for your discord bot token  
The `url_api` field is for Axie API. You have to find it by yourself as it is forbidden to make it public in Axie ToS.  
The `personal` part is for your informations. If you don't play the game you don't need to set-up a private key.  
The `scholars` part will contain a list of your scholar.  
You'll have to copy paste the **scholar1** block and fill the informations for every scholar of your scholarship.  

It contains the following informations :  
`ronin_address` is the ronin address of the scholar account  
`private_key` is the private key of the scholar account  
`discord_id` is the discord id of the scholar (**not** username like : username#1234)  
`payout_percentage` is the amount that you give to your scholar. 0.6 is for 60%.

### **5) Now let's start the install !**

To install, all you need to do is `chmod +x install_ubuntu.sh; sudo ./install_ubuntu.sh`  

If you get an error like "ImportError: No module named YOUR_MODULE_ERROR" try the command : `pip3 install YOUR_MODULE_ERROR` (replace module_error by your value)  


Once the script finished it's job, the bot should be working and be visible on your server (if you added it).  

You can confirm by typing the command : `ps -ef | grep pyaxie-bot.py` to see if the process is running.  
If you only see the "grep" command then it's not up. You can see the nohup file on your folder containing all the output.  
Or you can start the bot with `python3 pyaxie-bot.py` to see the errors in real time.

Remember to use : `nohup python3 ./pyaxie-bot.py &` when you finished.  
nohup is starting the process in background so you can close the shell after that.

To stop the bot simply type : `kill $(ps aux | grep 'pyaxie-bot.py' | awk '{print $2}')`  

And if you want to uninstall, just stop the bot + delete the pyaxie-bot folder.

## Usage

**Note :** Commands must be sent in DM to the BOT **OR** in a Discord channel where the bot is enabled.

**Commands for everybody :**

`$infos` = Send all the infos about your account  
`$infos 506011891353903121` = Send infos for the given discord ID  
`$qr` = Send your QR code  
`$mmr` = Send your current MMR  
`$rank` = Send your current rank  
`$axies` = Send the list of axies of your account  
`$axies 506011891353903121` = Send axies list of given discord ID  
`$profile` = Send link to the axie account of user  
`$profile 506011891353903121` = Send link to the axie account of the specified user  
`$self_payout 0xScholar_Personal_Address` = Allow scholar to claim and payout to the personal address they give. (NOT FULLY TESTED YET)  

**Commands for manager :**

`$claim 506011891353903121` = Claim for the given discord ID   
`$all_claim` = Claim for all the scholars   
`$all_mmr` = Send scholar list sorted by MMR  
`$all_rank` = Send scholar list sorted by rank  
`$all_axies`= Send list of all the axies in the scholarship   
`$all_profiles`= Send list of all the scholars profiles  
`$payout` = Split SLP and send the available SLP to manager and scholars  
`$payout me` = Send all scholarship SLP directly to manager account with no split  
`$transfer 0xfrom_address 0xto_addres amount` = Transfer SLP  

## Tips / infos

- A user that is not in the **secret.yaml** file, will not be able to use the bot.
- Talk in DM to the bot if you don't want people to see the result of the command.
- Go to the discord and try to find some help : https://discord.gg/gqaSv2PZbF



