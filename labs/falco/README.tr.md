---
title: Falco ile Çalışma Zamanı Güvenliği
lang: tr
slug: falco
section: security
order: 11
duration: 45
requires: [docker]
status: needs-review
---
# Falco ile Çalışma Zamanı Güvenliği

Tarama, yayına çıkmadan önce sorunları bulur — ama temiz bir imaj bile çalışmaya
başladıktan sonra saldırıya uğrayabilir. Biri bir web uygulamasını sömürür,
container içinde bir kabuk açar, bir sır dosyasını okur, bir araç kurar. Bunların
hiçbiri imaj taramasında görünmez, çünkü imaj iyiydi; saldırı olan *davranış*.

[Falco](https://falco.org) bir çalışma zamanı güvenlik aracı. Linux çekirdeğinin
sistem çağrılarını izler ve bir kurala uyan bir şey olduğunda uyarı üretir —
container içinde açılan bir kabuk, `/etc` altına bir yazma, asla dışarı
bağlantı kurmaması gereken bir süreçten çıkan bağlantı. CNCF'in mezun olmuş bir
projesi ve hem Kubernetes hem de düz Docker üzerinde çalışma zamanı tehdit
tespitinin fiili standardı.

<!-- outcomes:auto -->
## Bu lab ne işe yarıyor

Bir tarama, imajınızın derlendiği andaki halinin anlık görüntüsüdür. Container yayına geçtikten sonra *ne yaptığı* hakkında size hiçbir şey söylemez. Çalışma zamanı tespiti diğer yarısıdır: gerçek davranışı izler ve bir container asla yapmaması gereken bir şeyi yaptığında, tam o sırada size haber verir.

**Bu labdan sonra şunları yapabileceksiniz:**

- Falco'yu container motorunuza karşı çalıştırıp uyarılarını okumak
- bir Falco kuralının çekirdek syscall'larını insan okunur bir uyarıya nasıl eşlediğini anlamak
- bilerek bir tespit tetikleyip ürettiği uyarıyı bulmak
- önemsediğiniz bir davranış için kendi kuralınızı yazmak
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

Süre: yaklaşık 45 dakika.

**Docker Desktop** çalışıyor olmalı. Kontrol edin:

```
docker version
```

Çıktıda bir `Server:` bölümü görüyorsanız hazırsınız. Onun yerine hata
alıyorsanız Docker Desktop'ı başlatın ve balina simgesi hareket etmeyi
bırakana kadar bekleyin.

> Bütün komutları **deponun kök dizininden** çalıştırın; bu labdaki yollar ona göre yazıldı.

## Kaynaklar

- [Falco dökümantasyonu](https://falco.org/docs/)

- [Falco kural referansı](https://falco.org/docs/reference/rules/)

- [Desteklenen syscall alanları](https://falco.org/docs/reference/rules/supported-fields/)

- [CNCF manzarasında Falco](https://www.cncf.io/projects/falco/)

## Falco'yu Çalıştırmak

Falco, çekirdeğin başlattığı her süreci görebilmek için privileged bir container
olarak çalışır. Şu [Docker Compose dosyası](./docker-compose.yml) iki şey
başlatır: Falco'nun kendisi ve uyarıları tetiklemek için dürteceğimiz `target`
adında küçük bir `alpine` container'ı.

Falco normalde ilk çalıştırmada varsayılan kural setini internetten indirir.
Bu lab'ı kendine yeten tutmak için onu [bizim kendi kural dosyamıza](./rules.d/lab-rules.yaml)
[minimal bir yapılandırma](./falco.yaml) üzerinden yönlendiriyoruz; böylece tam
olarak bir kural yükler, başka hiçbir şey değil.

Her iki container'ı başlatın ve izleyebilmek için Falco'yu ön planda bırakın:

```
docker compose -f labs/falco/docker-compose.yml up
```

> İlk seferde Docker, birkaç yüz MB olan Falco imajını indirir. Sonrasında önbellekten gelir.

Falco başlangıç günlüğünü yazdırır. Satırlar arasında modern eBPF sürücüsünü
yüklediğini ve ardından kural dizinini okuduğunu görmelisiniz. Son işe yarar
satır `Rules match: ...` ya da `Loading rules from file /etc/falco/rules.d/...`
gibi görünür, ardından `Starting health webserver` gelir ve sonra sessizlik —
sessizlik iyidir, henüz şüpheli bir şey olmadığı anlamına gelir.

📋 Falco'nun temiz başladığını ve tam olarak bir kural yüklediğini doğrulayın.

<details>
  <summary>Nasıl yapılır?</summary>

Çıktının üst taraflarında yüklediği kuralları bildiren satıra bakın. Onu geçtiyseniz
ikinci bir terminal açıp son günlüğü okuyun:

```
docker logs falco | grep -i rule
```

Kuralları `/etc/falco/rules.d` içinden yüklediğini ve hata olmadığını görmelisiniz.
Onun yerine `Runtime error` ya da bir sürücü şikâyeti görüyorsanız, en alttaki
**Takılırsanız** bölümüne atlayın.

</details>

## Bir Uyarı Tetiklemek

Tek kuralımız, bir container içinde kabuk başladığında ateşlenir. `target`
container'ı yalnızca uyuyor, o yüzden içinde bir kabuk açalım.

**Falco'yu çalışır bırakın** ve bir **ikinci terminal** açın. Hedef container'a
exec yapın:

```
docker exec -it falco-target sh
```

Falco'nun çalıştığı terminale geri dönün. Kabuk açıldığı anda yeni bir satır
belirmeli — container adını, imajı ve komut satırını içeren bir `Warning`.

📋 Falco'nun ürettiği uyarıyı bulun ve hangi container ile süreci adlandırdığını okuyun.

<details>
  <summary>Nasıl yapılır?</summary>

Falco terminalinde satır şöyle görünür:

```
Warning Container icinde kabuk acildi (user=root container=falco-target image=alpine shell=sh parent=... cmdline=sh)
```

`container=falco-target` ve `shell=sh` alanları, Falco'nun tam olarak ne gördüğünü
size söylemesidir. Kabuktan çıkmak için ikinci terminalde `exit` yazın.

</details>

> Asıl fikir bu: imajı değiştirmediniz, bir port açmadınız. Bir süreç çalıştırdınız
> ve bir kural o sürecin ilginç olduğunu söylediği için Falco bildirdi. Falco'nun
> yaptığı her şey bu kalıp — syscall alanları üzerinde bir koşul ve bir çıktı satırı.

## Bir Falco Kuralını Okumak

[Kural dosyasını](./rules.d/lab-rules.yaml) açın. Bir kuralın önemli dört parçası var:

- `condition` - syscall alanları üzerindeki filtre. Bizimki şöyle diyor: bir `execve`
  çağrısı, çıkışında (`evt.dir = <`), bir container içinde (`container.id != host`),
  programın yaygın kabuklardan biri olduğu yerde.
- `output` - olaydan doldurulan `%alanlar` ile mesaj.
- `priority` - ne kadar yüksek sesli olduğu (`WARNING`, `ERROR`, ...). Uyarı ya da
  nöbet çağrısı verdiğiniz şey budur.
- `tags` - kuralları gruplamak ve filtrelemek için etiketler.

> Gerçek dağıtımlar, bilinen saldırı kalıplarını kapsayan yüzlerce topluluk kuralı
> yükler. Burada kazandığınız beceri bu koşulları okuyup yazmak, çünkü değerli
> kurallar *sizin* iş yüklerinize özgü olanlardır.

## Lab

Bir container'ın çalışma zamanında kurcalandığının klasik bir işareti, **içinde
bir paket yöneticisinin çalışmasıdır** — günler önce derlenmiş bir container'da
kimsenin `apk add` yapmaması gerekir. Bu tam olarak bir çalışma zamanı kuralının
yakalaması gereken türden bir davranış.

Bir container içinde paket yöneticisi çalıştığında ateşlenen yeni bir kural yazın,
onu kural dosyasına ekleyin, Falco'yu yeniden başlatın ve `target` container'ında
bir paket kurarak çalıştığını kanıtlayın. Kabuk uyarısından ayırt edilsin diye
ona `ERROR` önceliği verin.

> Takıldınız mı? [İpuçlarına](hints.md) bakın veya [çözümü](solution.md) inceleyin.

___

<!-- troubleshooting:auto -->
## Takılırsanız

**`Cannot connect to the Docker daemon`** - Docker Desktop çalışmıyor.
Başlatın ve balina simgesi hareket etmeyi bırakana kadar bekleyin.

**`port is already allocated`** - önceki bir labdan kalan konteyner o portu
hâlâ tutuyor. `docker ps` ile neyin çalıştığına bakın, eskisini
`docker rm -f <ad>` ile kaldırın.

**`The container name "/..." is already in use`** - aynı sebep, aynı çözüm:
`docker rm -f <ad>` deyip komutu tekrar çalıştırın.

**Falco bir sürücü ya da eBPF hatasıyla çıkıyor** - modern eBPF sürücüsü güncel
bir çekirdek ister. Docker Desktop'ta güncel olduğunuzdan emin olun (en yeni
Docker Desktop ve Windows'ta WSL2 arka ucu). Compose dosyasındaki privileged
bayrağı ile `/proc` ve `/dev` bağlamalarının hepsi gereklidir - onları
kaldırmayın.

**Kabuğu açtığınızda hiçbir uyarı belirmiyor** - Falco'nun kuralı gerçekten
yüklediğini (`docker logs falco | grep -i rule`) ve başka bir container'a değil
`falco-target`'a exec yaptığınızı kontrol edin.

Hâlâ takılıysanız: aşağıdaki **Cleanup** bölümü her şeyi sıfırlıyor, labı
temiz bir makineyle baştan yapabilirsiniz.


## Temizlik

Falco'yu terminalinde `Ctrl+C` ile durdurun, sonra bu lab'ın container'larını
kaldırın:

```
docker compose -f labs/falco/docker-compose.yml down
```

> Bu komut yalnızca bu lab'in baslattigi container'lari kaldırır. Tamamen
> temiz bir başlangıç istiyorsanız `docker ps` ile hâlâ çalışan varsa
> görebilirsiniz.
