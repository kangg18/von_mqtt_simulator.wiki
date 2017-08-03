**RPC Packet Structure **

1.Reset
  {"method":"reset","params":{"Immediate":"true"}}
  {"additionalInfo": {}, "results": "0"}


{"method":"beep"}
{"additionalInfo": {}, "results": "0"}


{"method":"gettdr","params":{"lastoffset":"-1"}}
{"additionalInfo": {"tdr": {"distance": 0, "bVolt": 0, "yaw_rot": 0, "course": 0, "engTemp": 0, "engload": 0, "lon": 0, "fuelS": 0, "ts": 0, "gVal": 0, "acc_xy": 0, "fc": 0, "tps": 0, "lat": 0, "encoded": 0, "tid": 0, "rpm": 0, "speed": 0, "s_mark": 0}}, "results": "0"}

{"method":"gettrip","params":{"lastoffset":"-1"}}
{"additionalInfo": {"trip": {"sudden_mark_decel": 0, "co2PerKm": 0, "t_lon": 0, "dtcType": 0, "max_accel": 0, "ecoTime": 0, "t_lat": 0, "iTime": 0, "max_rot": 0, "engTempMax": 0, "etime": 0, "max_decel": 0, "accelTime": 0, "tpsMax": 0, "co2Mass": 0, "tid": 0, "dtcCode": 0, "rTime": 0, "oSpeedTime": 0, "warmTime": 0, "h_lon": 0, "avgSpeed": 0, "h_lat": 0, "fcEffi": 0, "fcMass": 0, "stime": 0, "sudden_mark_rot": 0, "distance": 0, "maxSpeed": 0, "sudden_mark_accel": 0, "fCutTime": 0}}, "results": "0"}


{"method":"getrusage","params":{"from":"2016-07-31","to":"2017-07-31"}}
{"additionalInfo": {"rusage": {"receved": 0, "stime": 0, "sent": 0, "etime": 0}}, "results": "0"}


{"method":"stoppush"}
{"additionalInfo": "", "results": "0"}

{"method":"getVinfo"}
{"additionalInfo": {"vinfo": {"cylNo": 0, "vol": 0, "vin": "", "hybrid": 0, "fuel": 0, "modelcode": 0}}, "results": "0"}

{"method":"sendfwchunk","params":{"total_size":512348,"chunk_size":128,"chunk_index":1,"payload":"MFIXX23"}}
{"additionalInfo": "", "results": "0"}

{"method":"setSecuritylevel","params":{"level":"1"}}
{"additionalInfo": "", "results": "0"}

{"method":"clearAllData"}
{"additionalInfo": "", "results": "0"}

{"method":"getGPSKey"}
{"additionalInfo": {"gpskey": "AXSDM4354545DFDFDFDFDFDFDF"}, "results": "0"}


{"method":"sendUpdateInfo","params":{"type":"fw"}}
{"additionalInfo": "", "results": "0"}


{"method":"getdeviceinfo","params":{"type":"fw"}}
{"additionalInfo": {"device": {"network_id": 0, "complied_version": 0, "cardb_name": 0, "fw_version": 0, "obd2_supported_result": 0}}, "results": "0"}
