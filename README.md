# Claves releases

Builds of Claves for macOS, Windows and Linux, and the file every Claves reads to find a new version.
Download from the [latest release](https://github.com/VlaKek/claves-releases/releases/latest).

Claves is a desktop app for your projects: bots, sites, scripts, any folder or repository. It shows each
project on screens of its own, runs its commands when you say yes, and lets an AI of your choice make each
project an interface of its own. No account, no Claves servers, no telemetry.

## Install

The builds are not signed by Apple or Microsoft yet, so each system warns before the first start.

- **macOS 13.3 or later** (Apple Silicon and Intel): open the `.dmg` and drag Claves to Applications. Open
  Claves; when macOS says it cannot check the developer, press Done. Then open System Settings, Privacy &
  Security, and press "Open Anyway" next to Claves.
- **Windows 10 and 11:** run the `-setup.exe`. It installs Claves for your user only. If SmartScreen stops
  it, press More info, then Run anyway.
- **Linux (x86-64):** `sudo apt install ./<file>.deb` (Debian, Ubuntu), `sudo dnf install ./<file>.rpm`
  (Fedora), `sudo pacman -U ./<file>.pkg.tar.zst` (Arch), or make the `.AppImage`
  executable and run it. Claves keeps keys only in a Secret Service (GNOME Keyring or KWallet).

After that, Claves updates itself: once a day it checks this page, and a new version installs after your
click, only when it is signed with Claves's key.

## License

Claves is free for individuals; its source code is closed. Companies and other organizations need an extended
license, also when their staff use Claves in their work:
[contact the author](https://github.com/VlaKek/claves-releases/issues). The terms are in `LICENSE.txt` on
each release's page (in Russian, `LICENSE.ru.txt`) and in Claves itself: Settings, About, License.

## Security

Please report a security problem privately: the Security tab of this repository, "Report a vulnerability".

---

# Релизы Claves

Сборки Claves для macOS, Windows и Linux и файл, по которому каждый Claves находит новую версию. Скачать —
в [последнем релизе](https://github.com/VlaKek/claves-releases/releases/latest).

Claves — приложение для ваших проектов: ботов, сайтов, скриптов, любых папок и репозиториев. Оно показывает
каждый проект на его собственных экранах, выполняет его команды после вашего «да» и даёт выбранному вами ИИ
сделать каждому проекту свой интерфейс. Без регистрации, без серверов Claves, без телеметрии.

## Установка

Сборки пока не подписаны у Apple и Microsoft, поэтому при первом запуске система предупреждает.

- **macOS 13.3 и новее** (Apple Silicon и Intel): откройте `.dmg` и перетащите Claves в «Программы».
  Откройте Claves; когда macOS скажет, что не может проверить разработчика, нажмите «Готово». Затем
  «Системные настройки», «Конфиденциальность и безопасность», «Всё равно открыть» рядом с Claves.
- **Windows 10 и 11:** запустите `-setup.exe`. Он ставит Claves только для вашего пользователя. Если
  SmartScreen остановит запуск, нажмите «Подробнее», затем «Выполнить в любом случае».
- **Linux (x86-64):** `sudo apt install ./<файл>.deb` (Debian, Ubuntu), `sudo dnf install ./<файл>.rpm`
  (Fedora), `sudo pacman -U ./<файл>.pkg.tar.zst` (Arch) или сделайте `.AppImage`
  исполняемым и запустите. Ключи Claves хранит только в Secret Service (GNOME Keyring или KWallet).

Дальше Claves обновляется сам: раз в день проверяет эту страницу, а новая версия ставится после вашего
нажатия и только если подписана ключом Claves.

## Лицензия

Claves бесплатен для физических лиц; его исходный код закрыт. Компаниям и другим организациям нужна расширенная
лицензия, в том числе для работы их сотрудников:
[свяжитесь с автором](https://github.com/VlaKek/claves-releases/issues). Условия — в `LICENSE.txt` на странице
каждого релиза (по-русски — `LICENSE.ru.txt`) и в самом Claves: «Настройки» → «О Claves» → «Лицензия».

## Безопасность

О проблеме безопасности сообщайте закрыто: вкладка Security этого репозитория, «Report a vulnerability».
