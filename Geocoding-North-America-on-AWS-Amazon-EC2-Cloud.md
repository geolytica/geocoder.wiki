#Geocoder API

##Overview
Geocoder.ca has been fine tuning a geocoding engine for North America (USA and Canada) since 2004. Currently in its 11th year of operation it is a complete full stack geocoding engine.

Now available as an AMI (Amazon Machine Image) which means you can start your own geocoding engine on EC2 (Amazon's Server Cloud) to forward and reverse geocode locations in USA or Canada using our Geocoding API.

##AMI Instance Sizing
It will run on any type of instance from micro and up. However more memory and cpu means faster geocoding.

##Installation 
Just start an instance from the AMI and you are ready to go.

##API

After the instance point you can access the api internally at http://localhost or externally at http://myec2server.amazonaws.com/ 

The default api output is XML but you can also request the data in CSV, JSON and JSONp.

###Quick Start (For more examples http://geocoder.ca )

####XML
http://myec2server.amazonaws.com/1600%20pennsylvania%20avenue,Washington,DC
``
   <geodata>
   <latt>38.8745330000</latt>
   <longt>-76.9729480000</longt>
   <standard>
   <stnumber>1600</stnumber>
   <staddress>Pennsylvania Ave</staddress>
   <city>WASHINGTON</city>
   <prov>DC</prov>
   <confidence>0.8</confidence>
   </standard>
   <cid>-14375</cid>
   </geodata>
``
####JSON
http://myec2server.amazonaws.com/1600%20pennsylvania%20avenue,Washington,DC?json=1

{"standard":{"staddress":"Pennsylvania Ave","stnumber":"1600","prov":"DC","city":"WASHINGTON","confidence":"0.8"},"longt":"-76.972948","cid":"-14377","latt":"38.874533"}


####JSONp
http://myec2server.amazonaws.com/1600%20pennsylvania%20avenue,Washington,DC?json=1&callback=test

test({"standard":{"staddress":"Pennsylvania Ave","stnumber":"1600","prov":"DC","city":"WASHINGTON","confidence":"0.8"},"longt":"-76.972948","cid":"-14382","latt":"38.874533"});

####CSV
http://myec2server.amazonaws.com/1600%20pennsylvania%20avenue,Washington,DC?geoit=csv

200,8,38.8745330000,-76.9729480000
