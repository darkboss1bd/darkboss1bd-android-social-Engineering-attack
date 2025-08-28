# darkboss1bd-android-social-Engineering-attack

## Tested On :

* Kali Linux
* BlackArch Linux
* Ubuntu
* Fedora
* Kali Nethunter
* Termux
* Parrot OS
* OSX - Monterey v.12.0.1

## Installation

### Kali Linux / Arch Linux / Ubuntu / Fedora / Parrot OS / Termux

```bash
git clone https://github.com/darkboss1bd/darkboss1bd-android-social-Engineering-attack.git
cd darkboss1bd-android-social-Engineering-attack
chmod +x install.sh
./install.sh
```

### BlackArch Linux

```bash
sudo pacman -S darkboss1bd-android-social-Engineering-attack
```

### Docker

```bash
docker pull darkboss1bd/darkboss1bd-android-social-Engineering-attack
```

### OSX
```bash
git clone darkboss1bd-android-social-Engineering-attack
cd darkboss1bd-android-social-Engineering-attack
python3 darkboss1bd-android-social-Engineering-attack.py
````

In order to run in tunnel mode, install ngrok by running this command in the terminal:
```bash
brew install ngrok/ngrok/ngrok

ngrok http 8080
````

## Usage

```bash
python3 darkboss1bd-android-social-Engineering-attack.py -h

usage: darkboss1bd-android-social-Engineering-attack.py [-h] [-k KML] [-p PORT] [-u] [-v] [-t TEMPLATE] [-d] [--telegram token:chatId] [--webhook WEBHOOK]

options:
  -h, --help                            show this help message and exit
  -k KML, --kml KML                     KML filename
  -p PORT, --port PORT                  Web server port [ Default : 8080 ]
  -u, --update                          Check for updates
  -v, --version                         Prints version
  -t TEMPLATE, --template TEMPLATE      Auto choose the template with the given index
  -d, --debugHTTP                       Disable auto http --> https redirection for testing purposes 
                                        (only works for the templates having index_temp.html file)
  --telegram                            Send info to a telegram bot, provide telegram token and chat to use
                                        format = token:chatId separated by a colon
  --webhook                             Send events to a webhook endpoint to be processed
                                        Note : endpoint must be unauthenticated and accept POST request

#########################
# Environment Variables #
#########################

Some of the options above can also be enabled via environment variables, to ease deployment.
Other parameters can be provided via environment variables to avoid interactive mode.

Variables:
  DEBUG_HTTP            Same as -d, --debugHTTP
  PORT                  Same as -p, --port
  TEMPLATE              Same as -t, --template
  TITLE                 Provide the group title or the page title
  REDIRECT              Provide the URL to redirect the user to, after the job is done
  IMAGE                 Provide the image to use, can either be remote (http or https) or local
                        Note : Remote image will be downloaded locally during the startup
  DESC                  Provide the description of the item (group or webpage depending on the template)
  SITENAME              Provide the name of the website
  DISPLAY_URL           Provide the URL to display on the page
  MEM_NUM               Provide the number of group membres (Telegram so far)
  ONLINE_NUM            Provide the number of the group online members (Telegram so far)
  TELEGRAM              Provide telegram token and chat to use to send info to a telegram bot
                        format = token:chatId separated by a colon
  WEBHOOK               Provide the webhook url to forward the events to 
                        Note : endpoint should be unauthenticated and accept POST method
                        

##################
# Usage Examples #
##################

# Step 1 : In first terminal
$ python3 darkboss1bd-android-social-Engineering-attack.py

# Step 2 : In second terminal start a tunnel service such as ngrok
$ ./ngrok http 8080

###########
# Options #
###########

# Ouput KML File for Google Earth
$ python3 darkboss1bd-android-social-Engineering-attack.py -k <filename>

# Use Custom Port
$ python3 darkboss1bd-android-social-Engineering-attack.py -p 1337
$ ./ngrok http 1337

# Pre-select a specific template
$ python3 darkboss1bd-android-social-Engineering-attack.py -t 1

################
# Docker Usage #
################

# Step 1
$ docker network create ngroknet

# Step 2
$ docker run --rm -it --net ngroknet --name darkboss1bd-android-social-Engineering-attack

# Step 3
$ docker run --rm -it --net ngroknet --name ngrok wernight/ngrok ngrok http darkboss1bd-android-social-Engineering-attack:8080
```

## Local Tunnels
Use
```
ssh -R 80:localhost:8080 nokey@localhost.run
```
as an alterntive to ngrok


**Contact**
# Telegram: https://t.me/darkvaiadmin
# Website: https://serialkey.top/
