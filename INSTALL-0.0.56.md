# Установка и обновление Atlas PMS 0.0.56

Atlas помогает гостинице вести бронирования, размещение гостей, расчёты и уборку. Программа в разработке. Перед работой с реальными данными проверьте свои сценарии и восстановление из резервной копии.

[Файлы выпуска](https://github.com/JiMakc/Atlas-Releases/releases/tag/v0.0.56) · [Как сверить SHA-256](https://github.com/JiMakc/Atlas-Releases/blob/v0.0.56/VERIFY.md)

Выберите пакет для компьютера или сервера, где установлен Atlas. Если гостиница уже работает, сохраните открытые формы, проверьте резервную копию и следуйте инструкции по обновлению.

## macOS на Apple Silicon

Распакуйте архив в отдельную папку. При первой установке откройте «Установить Atlas», затем «Запустить Atlas». Для обновления запустите «Подготовить обновление Atlas», выберите папку действующей установки. В работающем Atlas откройте «Обновления» → «Проверить снова» → «Проверить совместимость». Сверьте версию и путь к установке. Подтвердите действие и нажмите «Установить обновление».

## Windows 11 x64

Для первой установки запустите EXE и откройте ярлык «Атлас». При обновлении оставьте прежний Atlas запущенным и откройте новый EXE под той же учётной записью Windows. Установщик проверит совместимость и сделает копию данных. Установщик Windows не подписан издателем. Не отключайте защиту Windows, если запуск заблокирован.

## Linux x64 и ARM64

В браузере доступны «Проверить снова» и «Скачать обновление». Для установки нужен администратор сервера.

Нужны Ubuntu с доступным PostgreSQL 17 или Debian 12/13, glibc 2.28+, systemd, APT, Python 3.10+, Bash, curl, sha256sum и права root или sudo. Команды выбирают архитектуру сервера и проверяют SHA-256 загрузчика и архива Atlas 0.0.56.

### Проверка существующей службы

По умолчанию в командах указана служба `atlas.service`. Если у вашей службы другое имя, замените его в командах проверки и обновления. Проверьте имя службы и версию в результате первой команды. При несовпадении остановитесь. Для действующей гостиницы не запускайте команду новой установки.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.56 \
  0.0.56 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  c5e75715866b863af2003d72eca078d90f4d3036cc7f57fc0ab5add1b6b25640 \
  30dcd274a0e2d9a3cbff3e47c4d85b0f73ab878a208386e42a4031188e6b94c7 \
  --update atlas.service
```

### Обновление после успешной проверки

На время обновления служба остановится. Установщик сохранит базу и файлы состояния, проверит восстановление копии и переключит службу на новую версию. При переходе с 0.0.55 схема базы остаётся прежней. Сохраните путь к журналу и копии, который появится в конце операции.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.56 \
  0.0.56 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  c5e75715866b863af2003d72eca078d90f4d3036cc7f57fc0ab5add1b6b25640 \
  30dcd274a0e2d9a3cbff3e47c4d85b0f73ab878a208386e42a4031188e6b94c7 \
  --update atlas.service --apply
```

### Новая установка на чистом сервере

**Только для новой гостиницы.** Пропустите этот раздел, если Atlas уже установлен.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.56 \
  0.0.56 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  c5e75715866b863af2003d72eca078d90f4d3036cc7f57fc0ab5add1b6b25640 \
  30dcd274a0e2d9a3cbff3e47c4d85b0f73ab878a208386e42a4031188e6b94c7
```

## Как узнать о новой версии

Сотрудники с правом просмотра обновлений увидят уведомление в Atlas. В разделе «Обновления» можно проверить версию и нажать «Скачать обновление». На Linux установку выполняет администратор сервера по инструкции для действующей службы.

## Проверка и возврат к предыдущей версии

1. До возобновления работы проверьте, что открылась нужная гостиница и установлена версия 0.0.56. Сравните даты и размещение по знакомой брони, оплату и остаток. На телефоне откройте шахматку, найдите бронь и вернитесь к списку номеров.
2. Если установка прервалась, сохраните журнал и резервную копию операции. Сначала выясните, какая версия запущена и завершил ли установщик автоматическое восстановление. Не запускайте вторую установку и не создавайте гостиницу заново.
3. Для перехода с 0.0.55 возврат программы допустим до начала новых записей и после проверки неизменности базы и конфигурации. На Linux администратор возвращает прежний путь программы в настройках той же службы из копии, сделанной перед обновлением. На Mac и Windows используйте проверенную копию прежней установки и процедуру восстановления для своей платформы.
4. Если появились новые брони, оплаты или другие изменения, сохраните актуальную базу. Проверьте восстановление в отдельной папке или на отдельном сервере. Замена действующей базы старой копией приведёт к потере изменений.

[К описанию проекта](README.md) · [Инструкция для 0.0.55](INSTALL-0.0.55.md)
