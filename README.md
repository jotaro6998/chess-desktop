# Chess Desktop

**Неофициальная оболочка Chess.com на Rust и Tauri 2.**

Проект не связан с Chess.com LLC, не поддерживается и не одобрен этой компанией. Chess.com и связанные товарные знаки принадлежат соответствующим правообладателям.

Unofficial project. Not affiliated with, endorsed by, or sponsored by Chess.com LLC.

Приложение открывает https://www.chess.com в отдельном окне со стандартными кнопками операционной системы. Требуется подключение к интернету. Код и ресурсы сайта не включены в этот репозиторий.

## Возможности и ограничения

- Минимальное окно сайта без собственной панели управления.
- Вход через логин и пароль на самом Chess.com.
- Обычное постоянное хранилище WebView для cookies и данных сайта. Срок действия сессии определяет Chess.com.
- Вход через Google не поддерживается. Apple и Facebook не проверены.
- Удалённому сайту не предоставлены команды Rust или разрешения Tauri. Собственного обработчика паролей нет.

Целевые платформы: Windows, Linux и macOS. Совместимость с сайтом и авторизация требуют проверки на каждой ОС; успешная работа всех функций пока не подтверждена.

## Установка из исходников

Готового проверенного установщика пока нет. Сборку выполняйте на целевой операционной системе.

### 1. Установите зависимости

Установите Git и стабильный Rust через [rustup](https://rustup.rs/). Полный перечень системных зависимостей приведён в [документации Tauri](https://v2.tauri.app/start/prerequisites/).

**Windows:** установите Visual Studio Build Tools с компонентом «Разработка классических приложений на C++», MSVC x64/x86 и Windows SDK. Также требуется [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). После установки откройте новый терминал.

**macOS:** установите Xcode Command Line Tools:

```sh
xcode-select --install
```

**Debian / Ubuntu:**

```sh
sudo apt update
sudo apt install build-essential pkg-config libwebkit2gtk-4.1-dev libxdo-dev libssl-dev librsvg2-dev libayatana-appindicator3-dev
```

Node.js для этого проекта не требуется.

### 2. Получите проект

Склонируйте репозиторий и перейдите в папку проекта:

```sh
git clone https://github.com/jotaro6998/chess-desktop.git
cd chess-desktop
```

Либо выберите **Code → Download ZIP** на странице репозитория и распакуйте архив.

### 3. Соберите и запустите

```sh
cargo run --release --locked
```

Первый запуск загружает зависимости и компилирует приложение. Для сборки без запуска:

```sh
cargo build --release --locked
```

Готовый исполняемый файл:

- Windows: `target/release/chess-desktop.exe`
- Linux и macOS: `target/release/chess-desktop`

На Windows запустите файл двойным щелчком или командой:

```powershell
.\target\release\chess-desktop.exe
```

На Linux и macOS:

```sh
./target/release/chess-desktop
```

В окне приложения выберите вход на Chess.com и используйте логин и пароль. Данные профиля системного браузера автоматически не импортируются.

## Если сборка не работает

**`link.exe not found` на Windows:** завершите установку компонентов C++ и Windows SDK в Visual Studio Installer. Попробуйте сборку в Developer PowerShell for VS.

**Не найдена WebKitGTK на Linux:** проверьте установку `libwebkit2gtk-4.1-dev` и зависимостей для своего дистрибутива по документации Tauri.

**Сайт не загружается:** проверьте доступ к https://www.chess.com в обычном браузере и подключение к интернету. Работа сайта зависит от Chess.com и системного WebView.

## Проверка проекта

```sh
cargo fmt --check
cargo check --locked
```

Вручную проверяются: загрузка сайта, изменение размера окна, вход по паролю, игра и задачи, сохранение сессии после перезапуска, выход из аккаунта.

Текущее состояние: форматирование и чтение Cargo manifest проверены; полная сборка на компьютере разработчика остановлена из-за отсутствующего MSVC `link.exe`. Исполняемый файл не создан. Запуск приложения и работа на Windows, Linux и macOS пока не проверены.

## Просьба
Пожалуйста сообщайте мне о багах || Please let me know about any bugs.
## Лицензия

Собственный исходный код и иконки этого проекта распространяются под [лицензией MIT](LICENSE). Зависимости распространяются под собственными лицензиями.

MIT не предоставляет прав на сайт, контент, логотипы или товарные знаки Chess.com. Использование сервиса регулируется [условиями Chess.com](https://www.chess.com/legal/user-agreement).

