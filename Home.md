Welcome to the KNXD-to-Homebridge wiki!


Info on the https://www.mdt.de/download/Archiv/MDT_TM_IP_Interface_02%20.pdf

IP Interface – SCN-IP000.02 

LAN IP http://192.168.178.213/knx.shtml

Tunneling Addresses	
15.15.241

15.15.242

15.15.243

15.15.244

UDP: 192.168.178.87

UDP: 192.168.178.87

UDP: 192.168.178.87

UDP: 192.168.178.87


Config.json

{
    "bridge": {
        "name": "Homebridge 4E5B",
        "username": "0E:91:ED:52:4E:5B",
        "port": 51649,
        "pin": "563-69-148"
    },
    "accessories": [],
    "platforms": [
        {
            "name": "Config",
            "port": 8581,
            "platform": "config"
        }
    ]
}




{ 
        "bridge": { 
                "name": "Homebridge", 
                "Username": "0E:91:ED:52:4E:5B", 
                "port": 51649, 
                "pin": "563-69-148"
        },
        "description": "This is an example configuration file for K$
        "platforms": [ {"name":"KNX", "platform":"KNX"}
        ],
        "accessories": [
         ]
 }

