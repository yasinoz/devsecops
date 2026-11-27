# Lab Çözümü

## İkinci bir imajı tarayıp içe aktarın

Tarama lab'ındaki eski Nginx web imajını derleyin, sonra onu yeni bir rapor
dosyasına tarayın:

```
docker build -t courselabs/web:nginx-1.14 ./labs/scanning/web

docker run --rm -v "${PWD}:/repo" aquasec/trivy:0.76.0 image --format json --output /repo/labs/defectdojo/reports/trivy-web.json courselabs/web:nginx-1.14
```

Onu **aynı** ürüne (`python-app`) **yeni** bir engagement altında içe aktarın;
böylece tek bir ürün artık iki imajdan bulguları topluyor:

```
curl -s -X POST http://localhost:8080/api/v2/import-scan/ -H "Authorization: Token YOUR_TOKEN" -F "scan_type=Trivy Scan" -F "product_name=python-app" -F "engagement_name=Web image scan" -F "auto_create_context=true" -F "file=@labs/defectdojo/reports/trivy-web.json"
```

## Bir bulguyu triyaj edin

Triyaj edilecek bir bulgu seçin. Bir aktif kritik bulgu isteyin ve JSON'dan
`id`sini okuyun:

```
curl -s -H "Authorization: Token YOUR_TOKEN" "http://localhost:8080/api/v2/findings/?active=true&severity=Critical&limit=1"
```

O bulguyu yanlış-pozitife çekin. `active=false` ile `false_p=true` ayarlamak,
onu aktif sayımdan çıkaran şeydir (`123`ü gerçek id ile değiştirin):

```
curl -s -X PATCH http://localhost:8080/api/v2/findings/123/ -H "Authorization: Token YOUR_TOKEN" -H "Content-Type: application/json" -d "{\"active\": false, \"false_p\": true}"
```

## Kaldığını doğrulayın

Aktif sayımı yeniden sorgulayın - triyajdan önceki sayıdan bir eksik:

```
curl -s -H "Authorization: Token YOUR_TOKEN" "http://localhost:8080/api/v2/findings/?active=true&limit=1"
```

Şimdi web taramasını yeniden içe aktarın. Triyaj edilen bulgu aktif olarak geri
**gelmez**, çünkü DefectDojo kararınızı hatırlıyor:

```
curl -s -X POST http://localhost:8080/api/v2/reimport-scan/ -H "Authorization: Token YOUR_TOKEN" -F "scan_type=Trivy Scan" -F "product_name=python-app" -F "engagement_name=Web image scan" -F "auto_create_context=true" -F "file=@labs/defectdojo/reports/trivy-web.json"
```

> Toplama katmanının tüm değeri budur. Tarayıcının hafızası yoktur - her
> çalıştırma aynı CVE'yi raporlar. DefectDojo, bu bulguya bir insanın baktığını
> ve "sorun değil" dediğini hatırlar, dolayısıyla sizi bir daha onunla rahatsız
> etmez. Tarama ile güvenlik açığı *yönetimi* arasındaki fark budur.
