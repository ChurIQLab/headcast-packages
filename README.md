# Пакеты HeadCast

Репозиторий apt программ системы HeadCast для Debian 12 и совместимых систем, amd64 и arm64. Исходного кода здесь нет.

| Программа | Назначение | Пакет | Служба | Данные | Админка |
|---|---|---|---|---|---|
| EpgCast | Сервер телепрограммы | `epgcast` | `epgcast` | `/var/lib/epgcast` | 8080 |
| Пульт | Мониторинг потоков MPEG-TS | `headcast-noc` | `noc` | `/var/lib/noc` | 8082 |

Выпуск HeadCast имеет общий номер; программы устанавливаются и обновляются независимо,
на одном сервере или разных машинах.

## Первая установка

Откройте [последний выпуск](https://github.com/ChurIQLab/headcast-packages/releases/latest),
скачайте `.deb` нужной программы для своей архитектуры (обычно `amd64`) и выполните
в папке с файлом одну из команд, подставив номер версии из имени файла:

```
sudo apt install ./epgcast_<версия>_amd64.deb
```

или для Пульта:

```sh
sudo apt install ./headcast-noc_<версия>_amd64.deb
```

Для ARM используйте файл `arm64`. Установка запускает выбранную службу.
Пакет EpgCast сам подключает общий репозиторий. При установке одного Пульта подключите
его вручную, если он ещё не настроен:

```sh
sudo install -m 0644 /usr/share/doc/headcast-noc/repo-key.gpg /usr/share/keyrings/epgcast-archive-keyring.gpg
```

Создайте `/etc/apt/sources.list.d/epgcast.list` с одной строкой:

```text
deb [signed-by=/usr/share/keyrings/epgcast-archive-keyring.gpg] https://churiqlab.github.io/headcast-packages stable main
```

Имена файла подключения и файла ключа сохранены для совместимости существующих установок.
Первый пароль admin: `/var/lib/epgcast/admin-password.txt` или
`/var/lib/noc/noc-admin-password.txt`. Смените его в админке выбранной программы.

## Обновление

Сделайте резервную копию выбранного компонента. Обновите индекс, затем только нужную программу:

```sh
sudo apt update
sudo apt install --only-upgrade headcast-noc
```

или EpgCast в согласованное окно перезапуска:

```
sudo apt install --only-upgrade epgcast
```

Обновление работающей программы перезапускает её службу. Пульт можно обновить отдельно
от EpgCast; базы и настройки программ независимы.

## Переход названия APT с EpgCast на HeadCast

После публикации индекса с `Origin: HeadCast` и `Label: HeadCast` APT на существующей
установке потребует подтвердить смену этих полей. В сообщении `sudo apt update`
проверьте адрес `https://churiqlab.github.io/headcast-packages` и переход обоих полей
с `EpgCast` на `HeadCast`. Подтвердите его в интерактивном запросе; если обновление
индекса остановилось на этих изменениях, выполните разово:

```sh
sudo apt-get --allow-releaseinfo-change-origin --allow-releaseinfo-change-label -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/epgcast.list -o Dir::Etc::sourceparts=- update
```

Два флага разрешают смену только Origin и Label. Параметры `sourcelist` и `sourceparts`
ограничивают запуск файлом подключения HeadCast; если у вас другой файл, подставьте
его фактический путь. Проверка подписи сохраняется. Затем выполните обычное
`sudo apt update` и `apt-cache policy epgcast headcast-noc`.

При собственном pinning замените `release o=EpgCast` и `release l=EpgCast` на
`HeadCast` в соответствующих правилах и проверьте приоритеты. Адрес репозитория,
ключ, пакеты, службы и данные сохраняются. Обновление индекса не устанавливает
пакеты и не перезапускает службы. Новая установка без старого индекса не требует
подтверждения смены имени.

Поведение описано в документации Debian [apt-secure(8)](https://manpages.debian.org/bookworm/apt/apt-secure.8.en.html#INFORMATION_CHANGES)
и [apt-get(8)](https://manpages.debian.org/bookworm/apt/apt-get.8.en.html#OPTIONS).

## Windows и ключ подписи

В том же выпуске лежат `epgcast-windows-amd64.exe` и `noc-windows-amd64.exe`.

Индекс подписан ключом `0086 E6DD 3EF0 FA2C 0F9F  69C2 1FD0 D6FA F5F6 D202`.
Его исторический UID `EpgCast Packages` сохранён; это действующий общий ключ HeadCast.
