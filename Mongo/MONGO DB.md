
برای نصب Mongo DB  ابتدا سه نود لینوکسی بالا می آوریم .


### مرحله اول  : STATIC IP

فرض کنید که IP  ها از طریق DHCP دچار اختلال شوند بعد از ری استارت سرور IP  ها عوض میشوند و وضعیت REPLICA ها مختل می شوند برای جلوگیری از این کار IP ها  STATIC  میکنیم 


ویرایش Netplan :

```
sudo nano /etc/netplan/50-cloud-init.yaml
```


محتوای فایل قبل از تغییر :

```
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
```

محتوای جایگزین :

```
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.76.12/24
      routes:
        - to: default
          via: 192.168.76.2
      nameservers:
        addresses:
          - 192.168.76.2
```

بررسی SYNTAX:


```
sudo netplan generate
```

اگر چیزی برنگردوند یعنی مشکلی از نظر سینتکسی وجود ندارد.

اعمال تغییرات :
```
sudo netplan try
```


### مرحله دوم : ارتباط میان سه نود

برای انجام این کار باید در فایل host هر سه نود ip ها را اضافه کنیم :

```
sudo nano /etc/hosts
```

```
192.168.76.11 mongo1
192.168.76.12 mongo2
192.168.76.13 mongo3
```

وضعیت ssh سرور هارو بررسی میکنیم :

```
sudo systemctl status ssh
```

