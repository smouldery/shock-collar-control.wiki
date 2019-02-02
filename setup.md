NOTE: this has been tested on Raspbian GNU/Linux 9 (stretch), and the automated script SHOULD work from a clean install once you have a working internet connection (this is required). results on other versions or on an existing raspbian 9 install.

# HARDWARE SETUP

# SOFTWARE INSTALL
## AUTOMATED INSTALL

NOTE: this has been tested on Raspbian GNU/Linux 9 (stretch), and the automated script SHOULD work from a clean install once you have a working internet connection (this is required). results on other versions or on an existing raspbian 9 install.

1. get your raspberry pi working and connected to the internet, with a working install of Raspbian, and make sure hardware 
2. navigate to the folder you'd like to install it. this is usually your home drive (you can use `cd ~/` to do this)
3. download https://raw.githubusercontent.com/smouldery/shock-collar-control/master/setup.sh to your pi - you can use the following command: `wget https://raw.githubusercontent.com/smouldery/shock-collar-control/master/setup.sh`
4. make sure your discord bot is set up and you have the token, for help on this see [this guide](https://discordpy.readthedocs.io/en/rewrite/discord.html)
5. run the script and provide your TOKEN when prompted, using `sudo ./setup.sh` (the script has to run as root due to the files we're modifying, and since we're installing packages.). this script will reboot your pi and it SHOULD start your bot automatically (make sure it's been invited to a channel). if it doesn't work first time, try rebooting your pi with `sudo reboot`

## manual install - most of these need to be run as root, the code will assume you're using 'sudo' not logged in as root.
1. update your os and packages with `sudo apt-get update && sudo apt-get upgrade`
2. install python and pip `sudo apt-get install -y python3 python3-pip`
3. install python modules with `sudo pip3 install gpiozero` and `sudo pip3 install gpiozero`
4. make the main bot directory with sudo mkdir \`pwd\`/collarbot/
5. download the python script from github with sudo wget -O \`pwd\`/collarbot/collarbot.py 'https://raw.githubusercontent.com/smouldery/shock-collar-control/master/collarbot.py'
6. add your bot token to the config file (this also creates the config file) sudo echo "TOKEN = '<yourtoken>' >> \`pwd\`/collarbot/collarbot_config.py (replace <yourtoken> with your discord bot token before running this!)
7. make the rc.local file executable with `sudo chmod +x /etc/rc.local`
8. add a line to rc.local to start the bot on boot with sudo sed -i -e '$i \python3 '\`pwd\`'/collarbot/collarbot.py &\n' /etc/rc.local
9. (OPTIONAL) add a file to warn users of the auto-install script if it's already installed, as the script does NOT check for duplicate rc.local entries and more than one bot running is bad news. `sudo echo "installed" >> /root/collarbot`
10. reboot your pi! `sudo reboot`

if it doesn't work, try another reboot.





