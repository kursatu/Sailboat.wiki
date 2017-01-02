*  Clone the project on your raspberrypi. It works on Raspian Jessie, Nov 2016.
It does not need to install any packages or python libs. 
*  Issue: sudo python lcd.py
 Open a browser on your raspberrypi.   http://localhost/
Or on your network and visit url http://<my_raspberry>/

***
* Turn your raspberrypi into a wifi hotspot using this article
using this article. https://help.ubuntu.com/community/WifiDocs/WirelessAccessPoint I had to change up/down events in the interfaces file to add metric for the default gateway and remove the gateway directive. Otherwise, with dual wifi cards it would not route. 
* Install samba and winbind to better resolve names


 

