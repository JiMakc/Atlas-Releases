# Установка и обновление Atlas PMS 0.0.55

Atlas помогает гостинице вести бронирования, размещение гостей, расчёты и уборку. Программа в разработке. Перед работой с реальными данными проверьте свои сценарии и восстановление из резервной копии.

[Файлы выпуска](https://github.com/JiMakc/Atlas-Releases/releases/tag/v0.0.55) · [Как сверить SHA-256](https://github.com/JiMakc/Atlas-Releases/blob/main/VERIFY.md)

Выберите пакет для компьютера или сервера, где установлен Atlas. Если гостиница уже работает, сохраните открытые формы, проверьте резервную копию и следуйте инструкции по обновлению.

## macOS на Apple Silicon

Распакуйте архив в отдельную папку. При первой установке откройте «Установить Atlas», затем «Запустить Atlas». Для обновления запустите «Подготовить обновление Atlas», выберите папку действующей установки и в ней откройте «Обновления» → «Проверить снова» → «Проверить совместимость».

## Windows 11 x64

Для первой установки запустите EXE и откройте ярлык «Атлас». При обновлении оставьте прежний Atlas запущенным и откройте новый EXE под той же учётной записью Windows. Установщик проверит совместимость и сделает копию данных. Не отключайте защиту Windows, если запуск заблокирован.

## Linux x64 и ARM64

Нужны Ubuntu с доступным PostgreSQL 17 или Debian 12/13, glibc 2.28+, systemd, APT, Python 3.10+, Bash, curl, sha256sum и права root или sudo. Команды выбирают архитектуру сервера и проверяют SHA-256 загрузчика и архива Atlas 0.0.55.

### Проверка существующей службы

Если ваша служба называется иначе, замените `atlas.service` в обеих командах. Проверьте имя службы и версию в результате первой команды.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.55 \
  0.0.55 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  d249ab57f426107918b13bb0574fc05434f67d96a9df625bd17ba3ab1dd5524e \
  b95544811cbfcdbffc2178aa2f17a90fbb1daf3a1ee66b77c5a37a50ab202c2e \
  --update atlas.service
```

### Обновление после успешной проверки

На время обновления служба остановится. Изменение схемы требует отдельной процедуры.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.55 \
  0.0.55 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  d249ab57f426107918b13bb0574fc05434f67d96a9df625bd17ba3ab1dd5524e \
  b95544811cbfcdbffc2178aa2f17a90fbb1daf3a1ee66b77c5a37a50ab202c2e \
  --update atlas.service --apply
```

### Новая установка на чистом сервере

Команда установит PostgreSQL 17 и создаст отдельную пустую гостиницу. Для первого входа используйте SSH-туннель из подсказки установщика.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.55 \
  0.0.55 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  d249ab57f426107918b13bb0574fc05434f67d96a9df625bd17ba3ab1dd5524e \
  b95544811cbfcdbffc2178aa2f17a90fbb1daf3a1ee66b77c5a37a50ab202c2e
```

## Как узнать о новой версии

Сотрудники с правом просмотра обновлений увидят уведомление в Atlas. В разделе «Обновления» можно проверить версию и нажать «Скачать обновление». На Linux установку выполняет администратор сервера по инструкции для действующей службы.

[К описанию проекта](README.md) · [Инструкция для Linux 0.0.54](LINUX-0.0.54.md)
