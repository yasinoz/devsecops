# Lab Çözümü

Yeni kural, kabuk kuralıyla aynı biçimde; farklı bir süreç listesi ve daha
yüksek bir önceliğe sahip. Tam kural [solution/package-manager.yaml](./solution/package-manager.yaml)
içinde:

```
- rule: Package manager run in container
  desc: A package manager was executed inside a running container at runtime
  condition: >
    evt.type = execve and evt.dir = < and
    container.id != host and
    proc.name in (apk, apt, apt-get, dpkg, yum, dnf, rpm)
  output: >
    Package manager started in container
    (user=%user.name container=%container.name image=%container.image.repository
    command=%proc.cmdline)
  priority: ERROR
  tags: [container, software_mgmt, lab]
```

Onu [rules.d/lab-rules.yaml](./rules.d/lab-rules.yaml) dosyasına ekleyin; böylece
dosya artık iki kuralı da tutar. Sonra Falco'yu yeniden başlatın ki dosyayı
yeniden okusun:

```
docker compose -f labs/falco/docker-compose.yml restart falco
```

Şimdi tetikleyin. `target` container'ı Alpine, dolayısıyla `apk` ile herhangi bir
şey kurun - ikinci bir terminal açıp şunu çalıştırın:

```
docker exec falco-target apk add --no-cache curl
```

Falco terminaline geri dönün; bu sefer bir `Warning` değil bir `Error` satırı
göreceksiniz, çünkü önceliği `ERROR` yaptınız:

```
Error Container icinde paket yoneticisi calisti (user=root container=falco-target image=alpine command=apk add --no-cache curl)
```

> Çalışma zamanı güvenliğinin tüm döngüsü bu: hangi davranışın önemli olduğuna
> karar verin, onu syscall alanları üzerinde bir koşul olarak ifade edin ve
> Falco'nun bunu sürekli izlemesine izin verin. Üretimde bu uyarıları bir
> terminalde okumak yerine bir toplayıcıya gönderirsiniz (Falcosidekick onları
> Slack'e, bir SIEM'e vb. dağıtır) - ama az önce yazdığınız kural orada çalışanın
> ta kendisi.
