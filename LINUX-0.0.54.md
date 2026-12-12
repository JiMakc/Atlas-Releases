# Atlas PMS 0.0.54 на Linux

[К выпуску](https://github.com/JiMakc/Atlas-Releases/releases/tag/v0.0.54) · [Проверка файлов](VERIFY.md) · [Все платформы](README.md)

**Если Atlas уже работает**, начните с проверки совместимости. **Для пустого сервера** перейдите к [новой установке](#install). Перенос гостиницы на другой сервер требует отдельного восстановления данных.

Каждый блок с командой можно целиком скопировать в терминал сервера. Команда выбирает архитектуру, скачивает с GitHub загрузчик и архив **именно версии 0.0.54**, сверяет обе суммы SHA-256 и запускает проверенный загрузчик. Аккаунт GitHub не нужен.

> [!IMPORTANT]
> Старое вложение `RELEASE.md` в выпуске 0.0.54 выбирает для Linux последнюю доступную версию. Используйте команды на этой странице, чтобы проверка и установка всегда относились к 0.0.54.

## Требования

- Сервер x64 (`x86_64`) или ARM64 (`aarch64`) с Ubuntu, для которой доступен PostgreSQL 17, либо Debian 12/13. Нужны systemd, APT, glibc 2.28 или новее и Python версии 3.10 или новее.
- Доступ к терминалу с правами `sudo` или root, Bash, curl, sha256sum и mktemp. Обычный веб-хостинг без управления службами не подходит.
- Минимум 2 ГиБ свободного места на разделах установки и дополнительное место для копии данных. Перед обновлением проверьте также место в `/var/backups`.

## Обновление с 0.0.53

### 1. Проверьте действующую службу

Оставьте Atlas запущенным. Узнайте точное имя службы, например командой `systemctl list-units --type=service 'atlas*.service'`. Если ваша служба называется иначе, замените `atlas.service` в конце **обеих** команд. Если подходящих служб несколько, сначала установите, какая обслуживает нужную гостиницу.

Первая команда проверит совместимость без переключения программы.

```bash
bash -c 'set -euo pipefail
base=$1
version=$2
installer_sha=$3
case "$(uname -m)" in x86_64) arch=x64; package_sha=$4 ;; aarch64) arch=arm64; package_sha=$5 ;; *) echo "Нужен Linux x64 или ARM64" >&2; exit 1 ;; esac
shift 5
package="Atlas-v$version-linux-$arch.tar.gz"
tmp=$(mktemp -d)
cleanup_atlas_download() { rm -f -- "$tmp/install-atlas-vps.py" "$tmp/$package"; rmdir -- "$tmp"; }
trap cleanup_atlas_download EXIT
download_atlas_asset() { curl -q --fail --silent --show-error --location --max-redirs 5 --connect-timeout 15 --max-time 600 --proto "=https" --proto-redir "=https" --max-filesize "$2" "$base/$1"; }
[[ "$package_sha" =~ ^[0-9a-f]{64}$ ]] || { echo "Неверная сумма пакета" >&2; exit 1; }
download_atlas_asset install-atlas-vps.py 131072 > "$tmp/install-atlas-vps.py"
download_atlas_asset "$package" 262144000 > "$tmp/$package"
printf "%s  %s\n" "$installer_sha" "$tmp/install-atlas-vps.py" "$package_sha" "$tmp/$package" | sha256sum -c -
set -- python3 -I -B "$tmp/install-atlas-vps.py" --archive "$tmp/$package" --sha256 "$package_sha" "$@"
if (( EUID )); then sudo "$@"; else "$@"; fi' atlas \
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.54 \
  0.0.54 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  469aa9944307498211323532a46d74208632b583ab2bf1cac875646e50c99d53 \
  12f593d05ff4ba5e17d5d6e3400289b1945aff7965d766d92fbf3f7cbdc2bf18 \
  --update atlas.service
```

Убедитесь, что в ответе указаны нужная служба и переход **0.0.53 → 0.0.54**. При ошибке остановитесь. Не запускайте вместо обновления чистую установку.

### 2. Подтвердите обновление

Согласуйте перерыв в работе, сохраните формы во всех окнах и дождитесь завершения операций. Убедитесь, что есть проверенная резервная копия гостиницы. Во время обновления выбранная служба временно остановится. Установщик сохранит копию, проверит восстановление и запуск с прежней базой. Миграция на другую схему в этот переход не входит.

```bash
bash -c 'set -euo pipefail
base=$1
version=$2
installer_sha=$3
case "$(uname -m)" in x86_64) arch=x64; package_sha=$4 ;; aarch64) arch=arm64; package_sha=$5 ;; *) echo "Нужен Linux x64 или ARM64" >&2; exit 1 ;; esac
shift 5
package="Atlas-v$version-linux-$arch.tar.gz"
tmp=$(mktemp -d)
cleanup_atlas_download() { rm -f -- "$tmp/install-atlas-vps.py" "$tmp/$package"; rmdir -- "$tmp"; }
trap cleanup_atlas_download EXIT
download_atlas_asset() { curl -q --fail --silent --show-error --location --max-redirs 5 --connect-timeout 15 --max-time 600 --proto "=https" --proto-redir "=https" --max-filesize "$2" "$base/$1"; }
[[ "$package_sha" =~ ^[0-9a-f]{64}$ ]] || { echo "Неверная сумма пакета" >&2; exit 1; }
download_atlas_asset install-atlas-vps.py 131072 > "$tmp/install-atlas-vps.py"
download_atlas_asset "$package" 262144000 > "$tmp/$package"
printf "%s  %s\n" "$installer_sha" "$tmp/install-atlas-vps.py" "$package_sha" "$tmp/$package" | sha256sum -c -
set -- python3 -I -B "$tmp/install-atlas-vps.py" --archive "$tmp/$package" --sha256 "$package_sha" "$@"
if (( EUID )); then sudo "$@"; else "$@"; fi' atlas \
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.54 \
  0.0.54 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  469aa9944307498211323532a46d74208632b583ab2bf1cac875646e50c99d53 \
  12f593d05ff4ba5e17d5d6e3400289b1945aff7965d766d92fbf3f7cbdc2bf18 \
  --update atlas.service --apply
```

Откройте прежний адрес гостиницы. Проверьте версию, вход, номерной фонд, знакомую бронь и последнюю оплату. При ошибке сохраните вывод команды и материалы в `/var/backups/atlas-updates/`. До проверки состояния службы и данных не повторяйте операцию.

<a id="install"></a>

## Новая установка

Используйте только для новой гостиницы. Команда установит PostgreSQL 17, создаст отдельный кластер `17/atlas`, пользователя Linux `atlas` и службу `atlas.service`. Для программы и её состояния нужны свободные пути `/opt/atlas` и `/var/lib/atlas`. Программа использует локальные порты 17890 и 15432. Node.js уже включён в архив.

```bash
bash -c 'set -euo pipefail
base=$1
version=$2
installer_sha=$3
case "$(uname -m)" in x86_64) arch=x64; package_sha=$4 ;; aarch64) arch=arm64; package_sha=$5 ;; *) echo "Нужен Linux x64 или ARM64" >&2; exit 1 ;; esac
shift 5
package="Atlas-v$version-linux-$arch.tar.gz"
tmp=$(mktemp -d)
cleanup_atlas_download() { rm -f -- "$tmp/install-atlas-vps.py" "$tmp/$package"; rmdir -- "$tmp"; }
trap cleanup_atlas_download EXIT
download_atlas_asset() { curl -q --fail --silent --show-error --location --max-redirs 5 --connect-timeout 15 --max-time 600 --proto "=https" --proto-redir "=https" --max-filesize "$2" "$base/$1"; }
[[ "$package_sha" =~ ^[0-9a-f]{64}$ ]] || { echo "Неверная сумма пакета" >&2; exit 1; }
download_atlas_asset install-atlas-vps.py 131072 > "$tmp/install-atlas-vps.py"
download_atlas_asset "$package" 262144000 > "$tmp/$package"
printf "%s  %s\n" "$installer_sha" "$tmp/install-atlas-vps.py" "$package_sha" "$tmp/$package" | sha256sum -c -
set -- python3 -I -B "$tmp/install-atlas-vps.py" --archive "$tmp/$package" --sha256 "$package_sha" "$@"
if (( EUID )); then sudo "$@"; else "$@"; fi' atlas \
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.54 \
  0.0.54 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  469aa9944307498211323532a46d74208632b583ab2bf1cac875646e50c99d53 \
  12f593d05ff4ba5e17d5d6e3400289b1945aff7965d766d92fbf3f7cbdc2bf18
```

### Первый вход

1. На своём компьютере откройте терминал. Замените `user` и `server` на имя пользователя SSH и адрес VPS и запустите туннель.

   ```sh
   ssh -N -L 17890:127.0.0.1:17890 user@server
   ```

2. Оставьте терминал открытым. В браузере этого же компьютера откройте `http://127.0.0.1:17890`.
3. Для локального мастера новой установки используйте временный логин `atlas-setup` и пароль `atlas`. Задайте свои постоянные логин и пароль, сохраните гостиницу и проверьте вход. После сохранения временный вход отключится.

Домен и HTTPS настраиваются отдельно. До завершения мастера оставьте доступ локальным. Не открывайте служебные порты Atlas и PostgreSQL в интернет.
