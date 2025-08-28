**Setting PAS**
```
**setparam 2004:servergpstracker.com;2005:8013;2006:0;102:0**
```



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


# setting interval update posisi kendaraan ke servergps
<table>
   <tr><td>Network</td><td>Status</td><td>MinPeriode (Detik)</td><td>Min Saved Records (Detik)</td><td>Send Periode (Detik)</td></tr>
   <tr><td>Home</td><td>Stop</td><td>10000:180</td><td>10004:1</td><td>10005:300</td></tr>
   <tr><td>Home</td><td>Moving</td><td>10050:60</td><td>10054:1</td><td>10055:60</td></tr>
   <tr><td>Roaming</td><td>Stop</td><td>10100:3600</td><td>10104:1</td><td>10105:0</td></tr>
   <tr><td>Roaming</td><td>Moving</td><td>10150:300</td><td>10154:1</td><td>10155:60</td></tr>
   <tr><td>Unknow</td><td>Stop</td><td>10200:240</td><td>10204:1</td><td>10205:180</td></tr>
   <tr><td>Unknow</td><td>Moving</td><td>10250:300</td><td>10254:1</td><td>10255:30</td></tr>
</table>

```
setparam 2004:twingps.com;2005:8012;2006:0;102:0
//unknow stop && move
setparam 10200:240;10204:1;10205:180;10250:40;10254:1;10255:40;10251:500;10252:35;10253:0
//home stop && move
setparam 10000:180;10004:1;10005:300;10050:50;10051:500;10052:35;10053:0;10054:1;10055:50
//roaming stop && move
setparam 10100:3600;10104:1;10105:0;10150:300;10151:1000;10152:35;10153:0;10154:1;10155:60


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

Buka blockir semua provider:
```
setparam 5500:0;5501:0;5502:0;5503:0;5504:0;5505:0;5506:0;5507:0;5508:0;5509:0;5510:0;5511:0;5512:0;5513:0;5514:0;5515:0;5516:0;5517:0;5518:0;5519:0;5520:0;5521:0;5522:0;5523:0;5524:0;5525:0;5526:0;5527:0;5528:0;5529:0;5530:0;5531:0;5532:0;5533:0;5534:0;5535:0;5536:0;5537:0;5538:0;5539:0;5540:0;5541:0;5542:0;5543:0;5544:0;5545:0;5546:0;5547:0;5548:0;5549:0;
```

Blockir Provider Seluler kecuali Telkomsel
```
Indosat
setparam 5500:510010

XL
setparam 5501:510011

atau Block Indosat dan XL sekaligus
setparam 5500:510010;5501:510011
```


