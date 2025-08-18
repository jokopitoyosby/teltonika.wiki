**Setting PAS**
```
//Interval update saat kendaran diam, 10000:60 //min periode
//Interval update saat kendaran diam, 10005:60 //send periode
//Interval update saat kendaran bergerak, 10050:60 //min periode
//Interval update saat kendaran bergerak, 10055:60 //send periode

**setparam 2004:servergpstracker.com;2005:8013;2006:0;102:0;10000:60;10005:60;10050:60;10055:60**
```

**Setting Interval***

setparam 10200:30;10205:30;10000:30;10005:30;10050:30;10055:30;10150:30;10155:30;10250:30;10255:30

**Setting Input ACC/Ignition SOurce**
  - catatan, default input ACC dengan mendeteksi External Power, harus diganti ke Digital Input
  - Lihat informasi lebih detil pada bagian Ignition settings di [Set Paramter](https://wiki.teltonika-gps.com/view/FMC150_Parameter_list)

`setparam 101:1`

perintah diatas mensetting input acc menggunakan Digital Input 1

# Roaming Network GSM operator code "Vehicle on STOP" parameters
setparam 10100:3600;10104:1;10105:0;10150:300;10200:3600;10250:300;10000:3600;10005:120

**Setting Jammer**
  - 50180 Priorty di buat 2 = High
  - 
`setparam 50180:2`

# Setting PowerCut
  setparam 11500:2;11502:0
  #11500:2 aktifkan mode high priority
  #11502:0 0:mode simple, 1:mode avance, external power+kecepatan=0

 # Home Network GSM operator code "Vehicle on STOP" parameters
```
10000	Uint16	3600	0	2592000	Min Period
10004	Uint8	1	1	255	Min Saved Records
10005	Uint16	120	0	2592000	Send Period

setparam 10000:120;10004:1;10005:120
```

# Home Network GSM operator code "Vehicle MOVING" parameters
```
10050	Uint16	300	0	2592000	Min Period
10051	Uint16	100	0	65535	Min Distance
10052	Uint8	10	0	180	Min Angle
10053	Uint8	10	0	100	Min Speed Delta
10054	Uint8	1	1	255	Min Saved Records
10055	Uint16	120	0	2592000	Send Period
setparam 10050:120;10054:1;10055:120
```
# Roaming Network GSM operator code "Vehicle on STOP" parameters
```
10100	Uint16	3600	0	2592000	Min Period
10104	Uint8	1	1	255	Min Saved Records
10105	Uint16	0	0	2592000	Send Period

setparam 10100:300;10104:1;10105:0
```

#Roaming Network GSM operator code "Vehicle MOVING" parameters
```
10150	Uint16	300	0	2592000	Min Period
10151	Uint16	100	0	65535	Min Distance
10152	Uint8	10	0	180	Min Angle
10153	Uint8	10	0	100	Min Speed Delta
10154	Uint8	1	1	255	Min Saved Records
10155	Uint16	0	0	2592000	Send Period

setparam 10150:300;10154:1;10155:0
```



# setting interval update posisi kendaraan ke servergps
<table>
   <tr><td>Network</td><td>Status</td><td>Code</td><td>MinPeriode</td><td>Send Periode</td><td>Min Saved Records</td></tr>
   <tr><td>Home</td><td>Stop</td><td>10000 (Min Period) =,10004(Min Saved Records), 10005(Send Periode)</td><td>300 detik</td><td>10005 - 60 detik</td><td>1</td></tr>
   <tr><td>Home</td><td>Moving</td><td>10050(Min Period) =,10054(Min Saved Records), 10055(Send Periode)</td><td>300detik</td><td>10055 - 30 detik</td><td>1</td></tr>
   <tr><td>Roaming</td><td>Stop</td><td>10100(Min Period) =,10104(Min Saved Records), 10105(Send Periode)</td><td>300detik</td><td>10105 - 60 detik</td><td>0</td></tr>
   <tr><td>Roaming</td><td>Moving</td><td>10150(Min Period) =,10154(Min Saved Records), 10155(Send Periode)</td><td>300detik</td><td>10155 - 30 detik</td><td>0</td></tr>
   <tr><td>Unknow</td><td>Stop</td><td>10200(Min Period) =,10204(Min Saved Records), 10205(Send Periode)</td><td>300detik</td><td>10205 - 60 detik</td><td>1</td></tr>
   <tr><td>Unknow</td><td>Moving</td><td>10250(Min Period) =,10254(Min Saved Records), 10255(Send Periode)</td><td>300detik</td><td>10255 - 30 detik</td><td>1</td></tr>
</table>

```
setparam 10000:60;10004:1;10005:60;10050:30;10054:1;10055:30;10100:60;10104:1;10105:60;10150:30;10154:1;10155:0;10200:60;10204:1;10205:60;10250:60;10254:1;10255:60
```

# setting blacklist operator provider, berikut ini daftar code operator

<table>
<tr><td>Operator</td><td>Code</td></tr>
<tr><td>telkomsel</td><td>51010</td></tr>
<tr><td>indosat    </td><td>51001</td></tr>
<tr><td>axis	   </td><td>51008</td></tr>
<tr><td>xl	   </td><td>51011</td></tr>
<tr><td>im3	   </td><td>51021</td></tr>
<tr><td>3</td><td>51089</td></tr>
</table>

# Contoh setting blacklist semua operator kecuali telkomsel
```
setparam 5500:51001;5501:51008;5502:51011;5503:51021;5504:51089
```
# Contoh setting blacklist semua operator kecuali telkomsel,indosat dan xl, yang sudah pernah disetting sebelumnya diset angka 0
```
setparam 5500:0;5501:51008;5502:0;5503:0;5504:51089
```

