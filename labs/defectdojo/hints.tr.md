# Lab İpuçları

**İkinci tarama**, zaten çalıştırdığınız aynı iki komut; iki şey değişiyor:
taranacak farklı bir imaj ve ilk raporu ezmemek için farklı bir çıktı dosyası.
Tarama lab'ındaki eski Nginx web imajını (`labs/scanning/web`) derleyip onu
tarayın - güvenilir biçimde gürültülüdür.

**Aynı ürüne içe aktarmak** toplamanın anahtarıdır. `import-scan`'i yine *aynı*
`product_name` (`python-app`) ama *yeni* bir `engagement_name` ile kullanın.
Yeni engagement sizin için oluşturulsun diye `auto_create_context=true` bırakın.
Artık tek bir ürün iki farklı imajdan bulgular tutuyor.

**Triyaj** tek bir bulgu üzerinde olur. Önce triyaj edilecek birini bulun -
bulgular uç noktası `severity=Critical` gibi filtreler alır ve JSON'daki her
bulgunun bir `id`si vardır. Sonra o bulguyu `/api/v2/findings/<id>/` adresine
bir `PATCH` ile güncelleyin. Onu aktif sayımdan çıkaran alanlar, `active`
(`false` yapın) ile birlikte `false_p` ya da `risk_accepted`den biri (`true`
yapın).

Triyajdan sonra aktif bulgu sayısını yeniden sorgulayın - bir eksik olmalı ve
taramayı yeniden içe aktarmak bulguyu geri getirmeyecek.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
