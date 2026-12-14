# Установка и обновление Atlas PMS 0.0.58

[Скачать выпуск](https://github.com/JiMakc/Atlas-Releases/releases/tag/v0.0.58) · [Сверить контрольные суммы](https://github.com/JiMakc/Atlas-Releases/blob/v0.0.58/VERIFY.md)

Выберите систему, на которой работает Atlas. Если гостиница открывается на телефоне, а база находится на сервере Linux, обновляется сервер.

> [!IMPORTANT]
> Для действующей гостиницы используйте обновление. Сохраните формы на всех устройствах, в том числе в окнах без связи. Дождитесь завершения операций с бронями и оплатами. Предупредите сотрудников о перерыве и убедитесь, что свежая резервная копия восстанавливается отдельно.

## Обновление сервера из браузера

Уведомление о новой версии видят сотрудники с правом просмотра обновлений. Установить её на сервере может только администратор гостиницы. Пакет загружается на сервер, даже если вы работаете с телефона.

### Первое подключение

Администратор сервера один раз подключает к нужной службе Atlas компонент обновлений. Для этого нужен отдельный комплект от издателя с открытым ключом Ed25519. Отпечаток ключа и контрольную сумму списка файлов получите по независимому доверенному каналу и сверьте до запуска. Установка самого архива Atlas не настраивает доверие автоматически.

На версиях 0.0.55 и 0.0.56 после подключения служба перезапускается с прежней версией. Если до установки сервер пришлось перезапустить ещё раз, попросите администратора повторить подключение. Начиная с 0.0.57 поддержка установки встроена в Atlas. Подключённая служба и доверенный ключ остаются нужны для следующих обновлений.

Если доступна только кнопка «Скачать обновление», проверьте роль и подключение службы. Скачивание архива на ваше устройство не меняет версию на сервере.

### Порядок действий

1. Откройте уведомление о новой версии или раздел «Обновления». Нажмите **«Проверить снова»**, затем **«Проверить совместимость»**. Сервер проверит подпись издателя, архитектуру и контрольную сумму пакета.
2. Сверьте текущую и предлагаемую версии. Если проверка не пройдена, остановитесь и передайте администратору сообщение Atlas.
3. Введите текущий пароль и фразу из плана. Подтвердите, что все формы сохранены, и нажмите **«Установить обновление»** один раз.
4. Оставьте окно открытым. На время работ доступ прервётся. Установщик сохранит данные и файлы состояния, проверит восстановление копии в отдельной базе и переключит программу на новую версию.
5. Дождитесь сообщения «Установлена версия 0.0.58.» и нажмите **«Открыть обновлённый Atlas»**. Перед возобновлением работы выполните проверку в конце инструкции.

При обновлении с 0.0.57 окно работает по правилам прежней версии. Подробный индикатор хода установки появится при следующем обновлении уже из 0.0.58. Если соединение прервалось, не отправляйте команду повторно. Дождитесь восстановления связи и уточните состояние установки.

## macOS на Apple Silicon

Распакуйте [архив для Mac](https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.58/Atlas-v0.0.58-macOS-arm64.tar.gz) в отдельную папку.

- **Первая установка.** Откройте «Установить Atlas», затем «Запустить Atlas».
- **Обновление.** Запустите «Подготовить обновление Atlas» и выберите папку действующей установки. В работающем Atlas откройте «Обновления» → «Проверить снова» → «Проверить совместимость». Сверьте версию и путь. Подтвердите действие и нажмите «Установить обновление». На медленном диске создание полной копии может занять продолжительное время.

## Windows 11 x64

Скачайте [установщик EXE](https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.58/Atlas-Setup-0.0.58-win-x64.exe). Проверьте SHA-256. Установщик не имеет подписи Authenticode. Если Windows блокирует запуск, не отключайте защиту.

- **Первая установка.** Откройте EXE под своей учётной записью Windows. Затем откройте ярлык «Атлас».
- **Обновление.** Оставьте прежний Atlas запущенным и откройте EXE под тем же пользователем Windows. Установщик проверит совместимость и сделает копию данных. После завершения воспользуйтесь прежним ярлыком.

## Команды для администратора Linux x64 и ARM64

Нужны Ubuntu с доступным PostgreSQL 17 или Debian 12/13, glibc 2.28+, systemd, APT, Python 3.10+, Bash, curl, sha256sum и права root или sudo. Команды выбирают архитектуру сервера и проверяют SHA-256 загрузчика и архива Atlas 0.0.58. Для проверки подписей службе обновлений нужен OpenSSL 3.

Если обновление уже запущено из браузера, пропустите этот раздел. Команды ниже предназначены для отдельной установки администратором сервера.

### Проверка существующей службы

В обеих командах для действующей гостиницы замените `atlas.service` на точное имя вашей службы, если оно отличается. Первая команда показывает план. Сверьте службу, текущую версию и целевую версию. При несовпадении остановитесь.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.58 \
  0.0.58 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  21692ac440fd4a96853414fdeb41845cbef06ee69fe82dbda070b36758d4b660 \
  94a453a5564494bbf2675d67a4040a42611cad9b99a6d079602b6f882952d340 \
  --update atlas.service
```

### Обновление после успешной проверки

Выполняйте в согласованное окно. Служба остановится. Установщик проверит восстановление резервной копии перед переключением версии. При переходе с 0.0.57 схема базы остаётся прежней. Сохраните путь к журналу и резервной копии.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.58 \
  0.0.58 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  21692ac440fd4a96853414fdeb41845cbef06ee69fe82dbda070b36758d4b660 \
  94a453a5564494bbf2675d67a4040a42611cad9b99a6d079602b6f882952d340 \
  --update atlas.service --apply
```

### Новая установка на чистом сервере

**Только для новой гостиницы.** Команда установит PostgreSQL 17 и создаст отдельную пустую гостиницу. Для первого входа используйте SSH-туннель из подсказки установщика.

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
  https://github.com/JiMakc/Atlas-Releases/releases/download/v0.0.58 \
  0.0.58 \
  03fb8b32c2fe47e92ec52616d9012b3b62278bb4426b53503e4dde7f251fc45a \
  21692ac440fd4a96853414fdeb41845cbef06ee69fe82dbda070b36758d4b660 \
  94a453a5564494bbf2675d67a4040a42611cad9b99a6d079602b6f882952d340
```

## Проверка и восстановление

1. До возобновления работы проверьте версию 0.0.58, вход и название гостиницы. Откройте знакомую бронь. Сверьте размещение, гостя, оплату и остаток.
2. Если окно потеряло связь или статус неясен, не повторяйте установку. Сохраните журнал и копию операции. Администратор проверяет, какая программа работает и завершилось ли восстановление.
3. Возврат к прежней программе допускается только до новых записей и после проверки неизменности базы и настроек. На Linux администратор восстанавливает прежнюю привязку той же службы к предыдущей программе из копии настроек, затем проверяет её с той же базой. На Mac и Windows используйте проверенную копию прежней установки и процедуру восстановления для своей платформы.
4. Если появились новые брони, оплаты или другие изменения, сохраните актуальное состояние. Сначала разберите восстановление на отдельной установке. Замена действующей базы старой копией приведёт к потере изменений.

Atlas находится в разработке. До переноса реальных данных проверьте свои сценарии и восстановление копии на отдельной установке.

[Описание проекта](https://github.com/JiMakc/Atlas-Releases/blob/v0.0.58/README.md) · [Установка версии 0.0.57](https://github.com/JiMakc/Atlas-Releases/blob/v0.0.57/INSTALL-0.0.57.md)
