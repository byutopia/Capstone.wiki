# Initial Setup

## Rainmachine

### Initial Setup
#### Setup the Device
Plug in the RainMachine device and wait a minute to load. It will ask you to set up an account. Enter an email and password you will remember. Next it will send a confirmation email in order to allow for remote access, this will be useful if you want to use the RainMachine app.
#### Setting up Zones
Depending on the device, there are 12-16 zones for each RainMachine. Each zone is connected to a sprinkler that you can customize. You do this by selecting the wrench icon, then clicking zones. It is recommended to name the zone based on the location of the sprinkler, for example: Front Lawn, Park, or East Lawn. Also set a time for the Zone to run, this is set in military time so be aware of that. From there you can customize how much water the zone will get by selecting the soil type, slope, and sun exporsure that the zone has.
#### Setting up Programs
RainMachine also allows for Programs, which are multiple zones set to run at a time. This is done by adding zones to programs. Go to Programs, click Add and name the Program. From here you customize it for the frequency the program should run, i.e. daily, even days, odd days, etc. Then choose a start time. Then go to the zones that need to be in this program and select the name of the program you want.

### Linking Up With The App
Search for RainMachine through the appropriate device app store and download. Once downloaded, open the app and click the menu on the left hand side of the screen. There you will see three options, click Remove Access. Here is where you will add the account that you used set up the RainMachine device. This will link the device with the app. In the side menu, you will also see View all devices. This is where it will list all devices associated with the account that you added. 

### Displaying Statistics
On the RainMachine Device

### Troubleshooting

## Wago

### Initial Setup

### Linking Up With The App

### Displaying Statistics

### Troubleshooting

## PurpleAir

### Initial Setup
The purple air devices are configured over a local wifi connection.  Connect to the broadcasted network that looks like AirMonitor_XXXX.  The purple air’s ip address on this network is 192.168.4.1. When accessed by this ip it brings up the purpleair web interface, with associated information.  There is a link at the top of the screen to configure wifi.  This brings up a list of in range wireless signals.  Choose the one to connect to and insert the password and click save.  Once they are connected to a network this temporary network disappears.  They obtain ip address via DHCP and thus to find the address you need using the devices mac address.  You can get the mac address directly from the devices, not though that leading zeros are dropped in the mac address. 
The IP address is used in the config file in the app/includes/ folder.  The purple air devices information can be viewed directly via IP, or at http://{IP}/json.   On the purple air website a devices information can be obtained using the link https://www.purpleair.com?show={purpleairid}. The purple air id is gained after registering the device with purpleair.  If the device is out of range of its configured wireless network on start up it begins broadcasting the local wifi once again.
### Google Map Flexibility
 
The google map points are dynamically added, so the more added to the config file, the more points that are added on the map itself.  If an IP isn’t reachable it isn’t added to the array that is passed to the frontend, and does not make it to the map.  In addition to this the server prints out the error associated with the ip address to the console.

### Linking Up With The App

The purple air controller accesses these IPs using get requests to get the IP’s longitude information.  If the IPs can’t be reached at http://{IP}/json  then they are not passed to the html jinja template.  This keeps the website from relying on purpleairs main services as it is accessing the information directly from the purple air devices. Jinja generates points on a google map that have popup iframe views of the data at each purple air device. 

### Troubleshooting

Ensure that the purple air devices are reachable.
If they are not look for the purple air wifi network being broadcasted.
Reconnect it to your wireless network again.
Ensure the IP addresses are correct in the config file
