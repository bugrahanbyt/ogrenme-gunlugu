# Linux Dosya İzinleri ve chmod Komutu

## Nerede karşılaştım?
Siber güvenlik temellerine ve Linux terminal komutlarına çalışırken, oluşturduğum bir betik (script) dosyasını çalıştırmak istediğimde izin hatası almam üzerine dosya izinleri ve chmod komutuyla karşılaştım.

## Ne öğrendim?
Linux'ta her dosyanın üç grup için izinleri vardır: dosya sahibi (u), grup (g) ve diğer kullanıcılar (o). Her izin sayısal olarak ifade edilir: okuma (r) = 4, yazma (w) = 2 ve çalıştırma (x) = 1. Üç haneli chmod sayısı bu değerlerin sırayla sahip, grup ve diğerleri için toplanmasıyla oluşturulur.

## Örnek
Terminalde izinleri görmek ve sayısal modla değiştirmek için kullanılan iki temel örnek:

```bash
# Dosyanın mevcut izinlerini listeleme
ls -l script.sh

# Sahibe rwx (4+2+1=7), gruba ve diğerlerine r-x (4+0+1=5) izni verme -> -rwxr-xr-x
chmod 755 script.sh

# Hassas bir dosyada sadece sahibe rw- (4+2=6) izni bırakma -> -rw-------
chmod 600 gizli.txt
```

## Kaynak
[chmod(1) - Linux manual page](https://man7.org/linux/man-pages/man1/chmod.1.html)
