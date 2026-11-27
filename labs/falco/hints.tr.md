# Lab İpuçları

Kopyalayacağınız çalışan bir kuralınız zaten var — [rules.d/lab-rules.yaml](./rules.d/lab-rules.yaml)
içindeki kabuk kuralı. Yeni kuralınız aynı biçimde; yalnızca süreç adları ve
öncelik değişiyor.

Önemli olan koşul `proc.name in (...)`. Kabuk kuralında bu liste kabuklardı. Bir
paket yöneticisi için, ikili dosyanın farklı dağıtımlarda gerçekte ne olarak
adlandırıldığını düşünün — Alpine'de `apk`, Debian ve Ubuntu'da
`apt`/`apt-get`/`dpkg`, RHEL ailesi imajlarında `yum`/`dnf`/`rpm`.

Yeni kuralı **aynı dosyaya**, kabuk kuralının altına ekleyin — bir kural dosyası
istediğiniz kadar kural tutabilir. Sonra Falco'nun dosyayı yeniden okuması
gerekir: onu `Ctrl+C` ile durdurup yeniden `docker compose ... up` yapın ya da
sadece `docker compose ... restart falco`.

Tetiklemek için, `target` container'ı Alpine, dolayısıyla paket yöneticisi `apk`.
Herhangi bir şey kurmak onu çalıştıracaktır.

> Daha fazlası lazım mı? [Çözüm](solution.md) burada.
