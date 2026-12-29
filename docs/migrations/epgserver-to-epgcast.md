# Переход с epgserver на EpgCast

До версии 1.2 программа называлась `epgserver`. Служба запускает файл по полному пути, поэтому при
переходе её нужно один раз переустановить. Каталог данных не меняется, файл базы по-прежнему
называется `epgserver.db`.

**Linux с пакетом** — [обычная установка пакета](../INSTALL.md). Пакет сам
переносит настройки службы. Старый файл `/usr/local/bin/epgserver` можно удалить, когда убедитесь, что всё работает.

**Linux без пакета:**

```sh
sudo /usr/local/bin/epgserver backup /var/lib/epgcast/backup/before-update.db.gz
sudo /usr/local/bin/epgserver uninstall
sudo install -m 755 /tmp/epgcast-linux-amd64 /usr/local/bin/epgcast
sudo epgcast install
sudo epgcast start
```

**Windows:** выполните `epgserver backup …` и `epgserver uninstall`, положите рядом `epgcast.exe`,
затем `epgcast install` и `epgcast start`.

Если при установке задавали `--listen` или `--data-dir`, укажите их снова. Старый файл можно удалить,
когда убедитесь, что всё работает.

[Все переходы](README.md).
