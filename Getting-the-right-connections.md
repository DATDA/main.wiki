# Get Connected to DATDA!

DATDA currently operates a number of servers that work hard to be useful to you. To gain access to these resources (ie: 'Connect to the Closet') you'll need to follow these steps. The steps don't necessarily need to be done in this order but they all need to be in place for you to connect and this order is the fastest:

#### #1. Talk to Allyson
Allyson Anderson (Allyson@uwyo.edu & EN????) manages our external access-list, and you need to talk to her to get yourself on that list. <br>

**Say:** *'Hi I'm [your name here] and I was told to ask you to put me on the DATDA AD Group so I can have access through the VPN to the club's servers. Here is my UWyo username [your username here]. Thank You Allyson I appreciate you doing that for me.'*

#### #2 DM the server admin on Discord (currently @bugg)
In order to get connected to anything you'll need an account on our gateway server ([jump box](https://en.wikipedia.org/wiki/Jump_server)).<br>

**Say:** *'Hi I'd like a user account on the gateway server. Here's my UWyo username [your UWyo username]'*

Then you get an email from (root)+datda.uwyo@gmail.com with your username:password!

Keep in mind that:
- The username may be publicly listed to aid in management
- It may take several days for your account to be created

#### #3 Figure out the PulseSecure VPN client!
Our external access is heavily restricted by UWIT. They aren't doing it because they don't trust us, rather they're doing it this way so we can do whatever sorts of attacks we want inside our network without fear they'll get out and disrupt any external networks/machines. With this comes added complication and with added complication comes PulseSecure. 

**The short:**<br>
PulseSecure is a software program that creates a VPN tunnel to a place just outside the campus network. From there you can directly connect to the gateway server (^^^). 

**The long:**
- [Download PuleSecure](https://uwyo.teamdynamix.com/TDClient/KB/ArticleDet?ID=9136) for your designated platform. There is Linux support, but you're on your own there. No-one has been able to get that to work. 
- [Setup for Windows](https://uwyo.teamdynamix.com/TDClient/KB/ArticleDet?ID=15874)
- [Setup for Mac](https://uwyo.teamdynamix.com/TDClient/KB/ArticleDet?ID=15876)
- [Setup for Linux](https://uwyo.teamdynamix.com/TDClient/KB/ArticleDet?ID=15878) *lol*

## On wit it!
#### So you've talked to Allyson and gotten on our access list, you have an account on the gateway server, and you've managed to get connected with PulseSecure? Congratulations. Hard part's over. 

#### Now we'll use [SSH](https://en.wikipedia.org/wiki/Secure_Shell) to connect to the gateway server.
- Windows? -> [Putty](https://www.putty.org/)
- Mac -> [Just open Terminal](https://support.rackspace.com/how-to/connecting-to-linux-from-mac-os-x-by-using-terminal/)
- Linux -> Open a shell/console/terminal/green-text-session and type `man ssh`

#### This next part may seem confusing, but it'll help clarify some strange things about our network. Skip if you want. ¯\\\_(ツ)\_/¯

With the VPN on, you're computer is chilling on a network just outside the campus network. This is not the network where our servers are, and the servers cannot get to where you are (one-way by design). When you connect to the closet servers (namely the gateway server) from this network, the network you're on will forward your request to the network the servers are on. Because of this, the addresses you use to connect to the servers are not the addresses the servers are at on their network (but the last digit always matches). 

So when you connect from your computer on the VPN, you'll be connecting to an address in the range:
`172.26.15.0/24`

But the sandbox network where all the servers are is in the range:
`10.11.11.0/24`

#### Lets Connect!

You first need to know the gateway server's IP address. This is currently `10.11.11.7`. As previously discussed ^^^ that means you're going to connect to `172.26.15.7`.

**Syntax for connecting:**<br>
`yourusername@172.26.15.?`<br>
Where ? specifies the gateway server's last digit(s). 

# Your Connected! 
Or not...
- Did you do all the steps? (*really?*) 
- Did the gateway server's IP change? (*DM the server admin*)
- Are you having problems with PuseSecure (*Go back to those links and find the troubleshooting tips*)
- Are you typing in the password you were given correctly? (*Maybe it was given to you incorrectly?*)
- Have you tried Google-ing your problem? (*Ask for help on Discord*)
