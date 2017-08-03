Welcome to the von_mqtt_simulator wiki!

1. Kinds of Data 

   From Device To Server 

   1) DriveSec. aka TDR(Tracked Driving Record) - Send the Sensor Information To Broker on realtime.
   2) Trip -  Send the Summarized Information To Broker after ignition off .
   3) GPSHello -  Send the GPS  and Time information  To Broker on GPS Locked State  
   4) Network Hello - Send the Device  information  To Broker after Igntiion on and Network Activation 
   5) Firmware Request - Send the Firmware chunk if the device need Firmware Update or received Send Update Info 
   6) Car DB Request - Send the Car DB chunk if the device need Car DB Update or received Send Update Info

   RPC: From Server to Device and Send the Result to Server 

   7) Reset - Receive the RPC Request on Device Reset from Server and Response the Result to Server.
   8) Beep -  - Receive the RPC Request on Device Beep Sound from Server and Response the Result to Server.
   9) Device Serial - Receive the RPC Request on Device Serial Number from Server and Response the Result to Server.
   10) Get TDR - Receive the RPC Request on Last offseted Stored TDR  from Server and Response the Result to Server.
   11) Get Trip - Receive the RPC Request on Last offseted Stored Trip  from Server and Response the Result to Server.
   12) Radio Usage -  Receive the RPC Request on Radio Usage Statistics  from Server and Response the Result to Server.
   13) Stop Push -  Receive the RPC Request to stop MQTT Message  from Server and Response the Result to Server.
   14) Send Firmware chunk - Receive the Firwmare  Chunk from Server and Response the Result to Server.
   15) Send Car DB Chunk - Receive the Car DB Chunk from Server and Response the Result to Server.
   16) Get Security Level -  Receive the RPC Request on Security Level  from Server and Response the Result to Server.
   17) Set Security Level - Receive the RPC Request to set Security Level  from Server and Response the Result to Server
   18) Clear All Data  - Receive the RPC Request to clear trip data and TDR data  from Server and Response the Result to Server
   19) Get GPS Key - Receive the RPC Request on GPS Key (AES128bit)  from Server and Response the Result to Server
   20) Send Update Info - Receive the RPC Request on necessity of update(FW,Car DB)  from Server and Response the Result to Server
   21) Get Device Info -  - Receive the RPC Request on Device Info  from Server and Response the Result to Server
    
