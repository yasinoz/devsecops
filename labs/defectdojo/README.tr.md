---
title: DefectDojo ile Güvenlik Açığı Yönetimi
lang: tr
slug: defectdojo
section: security
order: 12
duration: 60
requires: [docker]
status: needs-review
---
# DefectDojo ile Güvenlik Açığı Yönetimi

Artık imajları, bağımlılıkları, kodu ve çalışan uygulamaları tarayabiliyorsunuz.
Her araç kendi raporunu, kendi biçiminde yazdırıyor ve her çalıştırma sıfırdan
başlıyor. Bu ölçeklenmez: elli servis üzerinde on araç, haftada beş yüz rapor
eder ve hiçbir insan bunları okumaz. Dahası, aynı CVE her raporda belirir;
dolayısıyla neyin yeni olduğunu, neyi zaten triyaj ettiğinizi ve geçen ay birinin
kabul etmeye karar verdiği şeyi ayırt edemezsiniz.

[DefectDojo](https://www.defectdojo.org/) bulguların yaşadığı yerdir.
Tarayıcılarınızın çıktısını alır, bulguları çalıştırmalar ve araçlar arasında
tekilleştirir, durumlarını izler (aktif, yanlış pozitif, risk kabul edildi,
giderildi) ve beş yüz rapor yerine tek bir panel verir. Yaptığınız bütün
taramaları gerçekten kullanılabilir kılan toplama katmanı budur.

<!-- outcomes:auto -->
## Bu lab ne işe yarıyor

Tarama bulgu üretir; onları yönetmez. Bir toplama katmanı olmadan her tarama, neye zaten karar verdiğinizin hafızası olmayan taze bir CVE duvarıdır. DefectDojo kayıt sistemidir: hatırlar, tekilleştirir ve durumu izler; böylece bir kez triyaj ettiğiniz bir bulgu triyajlı kalır.

**Bu labdan sonra şunları yapabileceksiniz:**

- DefectDojo'yu çalıştırmak ve ürün / engagement / test / bulgu modelini anlamak
- bir tarayıcının çıktısını REST API üzerinden içe aktarmak
- aynı taramayı yeniden içe aktarmanın nasıl yığmak yerine tekilleştirdiğini görmek
- bir bulguyu triyaj etmek, böylece bilinen bir sorun her çalıştırmada gürültü olmaktan çıkar
<!-- /outcomes:auto -->

<!-- orientation:auto -->
## Bu lab nasıl işliyor

Bunu bir kez okuyun - bu eğitimdeki her lab aynı kurallarla yazıldı.

**Komutları nereye yazacaksınız.** Bir terminal açın ve bu depoyu kopyaladığınız
klasöre gidin. Windows'ta **PowerShell** kullanın (Başlat menüsünde aratın),
macOS veya Linux'ta **Terminal**. Labdaki bütün yollar depo kökünden yazıldı,
yani bir adım aksini söylemedikçe orada kalın.

**`>` ile başlayan satırlar açıklamadır, komut değildir.** Onları yapıştırmayın.
Yalnızca gri kod kutularının içindeki metin yazılır.

**📋 işareti "sıra sizde" demektir.** Onu gördüğünüzde adımı önce kendiniz
deneyin. Hemen altında cevabı saklayan kapalı bir **"Nasıl yapılır?"** oku var;
onu denedikten *sonra* açın, önce değil. Lablar bilerek böyle yazıldı: kendi
çözdüğünüz şeyi hatırlarsınız, yapıştırdığınızı değil.

**Bir komut hata verirse bu normal olabilir.** Bazı adımlar hatanın nasıl
göründüğünü göstermek için bilerek başarısız olur. Bir şeyin bozuk olduğuna
karar vermeden önce komutun üstündeki cümleyi okuyun.

**Takılırsanız** şu sırayla:

1. Komutun üstündeki paragrafı tekrar okuyun - cevap genelde oradadır.
2. **"Nasıl yapılır?"** okunu açın.
3. `hints.md` dosyasını açın, küçük bir yönlendirme verir.
4. `solution.md` dosyasını açın, tam cevap orada. Kullanmak serbest; okumadan
   kopyalamak değil.

**Bitirdiğinizde** en alttaki **Temizlik** bölümünü çalıştırın. Lablar aynı
portları ve container adlarını paylaşıyor; birinden kalan artık diğerini bozar.
<!-- /orientation:auto -->

<!-- prereqs:auto -->
## Başlamadan önce

Süre: yaklaşık 60 dakika.

**Docker Desktop** çalışıyor olmalı. Kontrol edin:

```
docker version
```

Çıktıda bir `Server:` bölümü görüyorsanız hazırsınız. Onun yerine hata
alıyorsanız Docker Desktop'ı başlatın ve balina simgesi hareket etmeyi
bırakana kadar bekleyin.

> DefectDojo yedi container çalıştırır ve birkaç GB RAM ister - Docker Desktop'a en az 4GB verin (Settings → Resources), yoksa uygulama çok yavaş açılır.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## Kaynaklar

- [DefectDojo dökümantasyonu](https://docs.defectdojo.com/)

- [DefectDojo REST API](https://docs.defectdojo.com/en/api/api-v2-docs/)

- [Desteklenen tarayıcılar / ayrıştırıcılar](https://docs.defectdojo.com/en/connecting_your_tools/parsers/)

- [OWASP proje listesinde DefectDojo](https://owasp.org/www-project-defectdojo/)

## DefectDojo'yu Başlatmak

Şu [Docker Compose dosyası](./docker-compose.yml) tüm platformu çalıştırır:
Django uygulaması dört rolde (web, zamanlayıcı, worker, tek seferlik
initializer), bir nginx ön uç, bir Postgres veritabanı ve bir Valkey (Redis)
kuyruğu.

Arka planda başlatın:

```
docker compose -f labs/defectdojo/docker-compose.yml up -d
```

`initializer` container'ı veritabanını ve admin kullanıcısını kurar, sonra çıkar
- ilk başlangıç, imajları çekip şemayı taşırken birkaç dakika sürer. Bitişini
izleyin:

```
docker compose -f labs/defectdojo/docker-compose.yml logs -f initializer
```

initializer günlükleri durup container çıktığında, DefectDojo
[http://localhost:8080](http://localhost:8080) adresinde hazırdır. Admin
kullanıcısı `admin` ve parola compose dosyasında `Lab-DevSecOps-2026!` olarak
ayarlanmıştır.

> O parola yalnızca lab için sabit yazıldı. Gerçek bir kurulum ilk açılışta rastgele bir parola üretir ve initializer günlüklerine yazdırır.

📋 Platformun ayakta olduğunu doğrulamak için arayüzü açıp giriş yapın.

<details>
  <summary>Nasıl yapılır?</summary>

[http://localhost:8080](http://localhost:8080) adresine gidin, `admin` /
`Lab-DevSecOps-2026!` girin ve panele düşersiniz. Boş - henüz bulgu yok. Sayfa
yüklenmiyorsa uygulama hâlâ şema taşıyor olabilir; bir dakika daha verin ve her
servisin çalıştığını `docker compose -f labs/defectdojo/docker-compose.yml ps`
ile doğrulayın.

</details>

## API Jetonu Almak

DefectDojo'yu REST API'si üzerinden, tıpkı bir pipeline'ın yapacağı gibi
süreceğiz. Önce bir jeton almak için admin olarak kimlik doğrulayın:

```
curl -s -X POST http://localhost:8080/api/v2/api-token-auth/ -H "Content-Type: application/json" -d "{\"username\": \"admin\", \"password\": \"Lab-DevSecOps-2026!\"}"
```

Yanıt `{"token":"..."}`. Jeton değerini kopyalayın - aşağıdaki her çağrı onu bir
`Authorization: Token <jetonunuz>` başlığında gönderir.

## Bir İmajı Tarayıp Sonuçları İçe Aktarmak

İçe aktarmak için bir tarama üretin. Tarama lab'ında tanıştığınız on yıllık
`python:3.4-alpine` imajını tarayıp Trivy'nin JSON çıktısını bu lab'ın klasörüne
yazacağız:

```
docker run --rm -v "${PWD}:/repo" aquasec/trivy:0.76.0 image --format json --output /repo/labs/defectdojo/reports/trivy.json python:3.4-alpine
```

Şimdi o raporu içe aktarın. `auto_create_context` bayrağı, yoksa ürünü ve
engagement'ı sizin için oluşturmasını DefectDojo'ya söyler:

```
curl -s -X POST http://localhost:8080/api/v2/import-scan/ -H "Authorization: Token YOUR_TOKEN" -F "scan_type=Trivy Scan" -F "product_type_name=DevSecOps Lab" -F "product_name=python-app" -F "engagement_name=Image scan" -F "auto_create_context=true" -F "file=@labs/defectdojo/reports/trivy.json"
```

Yanıt içe aktarmayı özetler - kaç bulgu oluşturulduğunu. Arayüzde **Products →
python-app** artık bir engagement ve bir test altında gruplanmış bulguları
gösterir.

📋 DefectDojo'nun artık kaç aktif bulgu izlediğini API ile öğrenin.

<details>
  <summary>Nasıl yapılır?</summary>

Bulgular uç noktası herhangi bir filtre için bir `count` alanı döndürür. Yalnızca
aktif bulguları isteyin:

```
curl -s -H "Authorization: Token YOUR_TOKEN" "http://localhost:8080/api/v2/findings/?active=true&limit=1"
```

JSON'un en üstündeki `count` değerini okuyun - `limit`ten bağımsız olarak aktif
bulguların toplam sayısı budur. Büyük bir sayı; onları yönetmek için bir araca
ihtiyaç duymanın sebebi de bu.

</details>

## Tekilleştirme: Aynı Taramayı Yeniden İçe Aktarmak

Bir pipeline her build'de aynı taramayı çalıştırır. Her çalıştırma taze bulgular
oluştursaydı paneliniz her gün ikiye katlanırdı. DefectDojo tekilleştirir. Tam
olarak aynı raporu `reimport-scan` uç noktasıyla yeniden içe aktarın:

```
curl -s -X POST http://localhost:8080/api/v2/reimport-scan/ -H "Authorization: Token YOUR_TOKEN" -F "scan_type=Trivy Scan" -F "product_name=python-app" -F "engagement_name=Image scan" -F "auto_create_context=true" -F "file=@labs/defectdojo/reports/trivy.json"
```

Yanıt `new_findings: 0, reactivated_findings: 0, closed_findings: 0` gibi bir şey
bildirir. Hiçbir şey değişmedi, çünkü DefectDojo ilk içe aktarmadaki her bulguyu
tanıdı. Sürekli taramayı kullanılabilir kılan davranış budur: yalnızca gerçekten
yeni sorunlar yeni olarak görünür.

## Lab

Toplama ancak birden fazla tarama beslendiğinde işe yarar. **İkinci** bir imaj
tarayın - tarama lab'ındaki eski Nginx web imajı güzel bir gürültülü örnek - ve
onu **aynı** ürüne yeni bir engagement altında içe aktarın. Sonra tek başına
taramanın asla izin vermediği şeyi yapın: bir bulgu seçip onu API üzerinden
**triyaj** edin, yanlış pozitif ya da risk kabul edildi olarak işaretleyin;
böylece aktif sayımdan düşsün ve bir sonraki içe aktarmada da dışarıda kalsın.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___

<!-- troubleshooting:auto -->
## Takılırsanız

**`Cannot connect to the Docker daemon`** - Docker Desktop çalışmıyor.
Başlatın ve balina simgesi hareket etmeyi bırakana kadar bekleyin.

**`port is already allocated`** - önceki bir labdan kalan konteyner o portu
hâlâ tutuyor. `docker ps` ile neyin çalıştığına bakın, eskisini
`docker rm -f <ad>` ile kaldırın.

**Arayüz 502 döndürüyor ya da yüklenmiyor** - uygulama hâlâ başlıyor. DefectDojo
ağırdır; bir dakika bekleyin, sonra her servisin ayakta olduğunu
`docker compose -f labs/defectdojo/docker-compose.yml ps` ile kontrol edin.
`uwsgi` servisi web uygulamasıdır - sürekli yeniden başlıyorsa günlüklerini
okuyun.

**API'den `401 Unauthorized`** - jeton yanlış ya da süresi dolmuş.
`api-token-auth` çağrısını yeniden yapın ve yeni jetonu, çevresinde boşluk
olmadan kopyalayın.

**İçe aktarma `0` bulgu döndürüyor** - Trivy raporunun gerçekten yazıldığını
(`labs/defectdojo/reports/trivy.json` büyük bir dosya olmalı) ve `scan_type`
değerinin tam olarak `Trivy Scan` olduğunu kontrol edin.

Hâlâ takılıysanız: aşağıdaki **Cleanup** bölümü her şeyi sıfırlıyor, labı
temiz bir makineyle baştan yapabilirsiniz.


## Temizlik

Bu lab'ın container'larını **ve** birimlerini kaldırın - DefectDojo verisini
birimlerde tutar, düz bir `down` veritabanını geride bırakır:

```
docker compose -f labs/defectdojo/docker-compose.yml down -v
```

> Bu komut yalnızca bu lab'in baslattigi container'lari kaldırır. Tamamen
> temiz bir başlangıç istiyorsanız `docker ps` ile hâlâ çalışan varsa
> görebilirsiniz.
