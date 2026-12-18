# Локальная установка на Windows 11 с WSL2

Инструкция рассчитана на Ubuntu 22.04 внутри WSL2. Сейчас папка содержит документацию. Раздел «Первичное создание приложения» нужен один раз. После появления `artisan` начинайте с установки инструментов и переходите к разделу «Зависимости и конфигурация».

## 1. Проверка WSL2

В PowerShell на Windows выполните:

```powershell
wsl --status
wsl --version
wsl --list --verbose
```

Для `Ubuntu-22.04` в столбце `VERSION` должно стоять `2`. Если WSL отсутствует, выполните `wsl --install -d Ubuntu-22.04` и перезагрузите Windows по запросу. Для существующего дистрибутива в WSL1 используйте `wsl --set-version Ubuntu-22.04 2`. Имя в командах должно совпадать с именем из списка.

Откройте Ubuntu командой `wsl -d Ubuntu-22.04`. Далее выполняйте команды в Bash внутри Ubuntu.

```bash
cd /home/do0b3r/do0b3r/backery
pwd
cat /etc/os-release
ps -p 1 -o comm=
```

Ожидаются каталог проекта в `/home` и `VERSION_ID="22.04"`. Храните проект в файловой системе Linux. Из Windows папка доступна по пути `\\wsl.localhost\Ubuntu-22.04\home\do0b3r\do0b3r\backery`. [Настройка среды WSL от Microsoft](https://learn.microsoft.com/windows/wsl/setup/environment)

## 2. Системные пакеты

```bash
sudo apt update
sudo apt install ca-certificates curl git openssh-client unzip rsync postgresql postgresql-client
git --version
ssh -V
psql --version
rsync --version
```

`git` и `openssh-client` нужны для GitHub, `curl` и `ca-certificates` — для загрузок по HTTPS, `unzip` — для распаковки пакетов, `rsync` — для первичного переноса заготовки Laravel. Пакеты PostgreSQL устанавливают локальный сервер, `psql` и `pg_isready`.

## 3. PHP, Composer и Laravel Installer

Laravel 13 требует PHP от 8.3. Для локальной установки используем **PHP 8.5**, Composer 2 и Laravel Installer. Штатный PHP 8.1 в Ubuntu 22.04 не удовлетворяет требованиям Laravel 13. [Требования Laravel](https://laravel.com/php/docs/13.x/deployment#server-requirements) · [Пакеты PHP в Ubuntu 22.04](https://packages.ubuntu.com/jammy/php8.1-pgsql)

```bash
command -v php composer laravel
php -v
composer --version
laravel --version
```

Если подходящих PHP и Composer нет, скачайте официальный установщик Laravel для Linux и просмотрите скрипт. Если PHP и Composer уже подходят, а нужен только Laravel Installer, выполните `composer global require laravel/installer`. Его каталог исполняемых файлов покажет `composer global config bin-dir --absolute`. Этот каталог должен быть в `PATH`. [Установка Laravel](https://laravel.com/php/docs/13.x/installation)

```bash
bakery_php_installer="$(mktemp)"
curl -fsSL https://php.new/install/linux/8.5 -o "$bakery_php_installer" &&
    bash -n "$bakery_php_installer" &&
    less "$bakery_php_installer"
```

После успешной загрузки и просмотра выполните `bash "$bakery_php_installer"` в той же оболочке. Откройте новый терминал Ubuntu и повторите проверку версий.

Проверьте расширения PHP и диагностику Composer:

```bash
php --ini
php -r '$required = ["ctype", "curl", "dom", "fileinfo", "filter", "gd", "hash", "iconv", "libxml", "mbstring", "openssl", "pcre", "PDO", "pdo_pgsql", "pdo_sqlite", "session", "simplexml", "tokenizer", "xml", "xmlreader", "xmlwriter", "zip", "zlib"]; $missing = array_filter($required, fn ($ext) => !extension_loaded($ext)); if ($missing) { fwrite(STDERR, "Missing: ".implode(", ", $missing).PHP_EOL); exit(1); } echo "PHP extensions OK".PHP_EOL;'
composer diagnose
```

`pdo_pgsql` нужен для подключения приложения к PostgreSQL, `pdo_sqlite` — для генерации заготовки и тестов с SQLite в памяти. `gd`, `zip` и XML-расширения использует библиотека Excel. При отсутствии расширений сверьте `command -v php` и `php --ini`. Composer и Artisan должны использовать одну установку PHP. [Требования PhpSpreadsheet](https://github.com/PHPOffice/PhpSpreadsheet/blob/master/composer.json)

## 4. Node.js и npm

Используем **Node.js 24 LTS** и npm. Если `node --version` уже показывает `v24.x`, а `npm --version` возвращает версию, пропустите установку. Иначе скачайте установщик `nvm` внутри Ubuntu. [Документация nvm](https://github.com/nvm-sh/nvm/tree/v0.40.8)

```bash
bakery_nvm_installer="$(mktemp)"
curl -fsSL https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.8/install.sh -o "$bakery_nvm_installer" &&
    bash -n "$bakery_nvm_installer" &&
    less "$bakery_nvm_installer"
```

После успешной загрузки и просмотра выполните `bash "$bakery_nvm_installer"` и откройте новый терминал Ubuntu.

```bash
command -v nvm
nvm install 24
nvm alias default 24
nvm use 24
node --version
npm --version
command -v node npm
```

Пути к `node` и `npm` должны вести к инструментам Linux. При установке через `nvm` они находятся в `~/.nvm`.

## 5. PostgreSQL

Если `ps -p 1 -o comm=` показал `systemd`, запустите службу командой `sudo systemctl enable --now postgresql`. Для WSL без systemd используйте `sudo service postgresql start` и повторяйте её после остановки WSL, если сервер не запустился. [Службы systemd в WSL](https://learn.microsoft.com/windows/wsl/systemd)

```bash
pg_lsclusters
pg_isready -h 127.0.0.1 -p 5432
```

Ожидается `accepting connections`. Если у нужного кластера другой порт, используйте его в проверках и в `.env`.

При первой настройке откройте `sudo -u postgres psql` и создайте отдельную роль и базу. Если они уже существуют, используйте действующие локальные учётные данные проекта.

```sql
CREATE ROLE backery LOGIN;
\password backery
CREATE DATABASE backery OWNER backery;
\q
```

`\password` интерактивно запросит пароль. Проверьте подключение:

```bash
psql -h 127.0.0.1 -p 5432 -U backery -d backery -W \
    -c 'SELECT current_database(), current_user;'
```

Оба значения должны быть `backery`. [Роли PostgreSQL](https://www.postgresql.org/docs/14/database-roles.html) · [Создание базы данных](https://www.postgresql.org/docs/14/manage-ag-createdb.html)

## 6. Первичное создание приложения

Выполняйте этот шаг, пока в папке проекта лежит только документация. Сгенерируйте официальный React Starter Kit во временной папке. SQLite используется только для первоначальной генерации. Конфигурацию рабочей копии переключим на PostgreSQL ниже. [React Starter Kit](https://laravel.com/php/docs/13.x/starter-kits#react)

```bash
cd /home/do0b3r/do0b3r/backery
bakery_bootstrap="$(mktemp -d)"
(
    cd "$bakery_bootstrap" &&
    laravel new backery --react --phpunit --database=sqlite --no-boost --no-node --no-interaction
)
```

После успешной генерации перенесите заготовку из той же оболочки. Команда сохраняет существующую документацию и пропускает локальные настройки, зависимости и временную БД заготовки.

```bash
test -f "$bakery_bootstrap/backery/artisan" && test ! -e artisan &&
    rsync -a --ignore-existing \
        --exclude='/.git/' --exclude='/.env' \
        --exclude='/vendor/' --exclude='/node_modules/' \
        --exclude='/database/database.sqlite' \
        --exclude='/README.md' --exclude='/INSTALL.md' \
        --exclude='/AGENTS.md' --exclude='/START.md' \
        "$bakery_bootstrap/backery/" ./
```

Проверьте наличие `artisan`, `composer.json`, `package.json` и `.env.example`. Манифесты описывают зависимости, а `composer.lock` и `package-lock.json` фиксируют разрешённые версии. Добавьте оба lock-файла в Git после их появления.

## 7. Зависимости и конфигурация

Выполняйте из корня проекта после создания заготовки или получения копии с GitHub:

```bash
cd /home/do0b3r/do0b3r/backery
test -f .env || cp .env.example .env
composer install
composer check-platform-reqs
php artisan --version
```

Выполните `npm ci`, если `package-lock.json` уже есть, или `npm install` при первой настройке заготовки без npm lock-файла. Starter Kit устанавливает Laravel и серверный адаптер Inertia через Composer, а React 19, TypeScript, Inertia 3, Tailwind и компоненты интерфейса — через npm. [Зависимости Starter Kit](https://github.com/laravel/react-starter-kit)

В `.env` задайте локальные параметры и сохраните остальные настройки из шаблона. Замените значение `DB_PASSWORD` своим паролем. Параметры `DB_*` должны быть заданы по одному разу.

```dotenv
APP_NAME=Backery
APP_URL=http://localhost:8000

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=backery
DB_USERNAME=backery
DB_PASSWORD="ВАШ_ЛОКАЛЬНЫЙ_ПАРОЛЬ"
```

Если `APP_KEY` пуст, один раз выполните `php artisan key:generate`. Для существующего рабочего `.env` сохраните текущий ключ. Примените миграции к локальной базе и соберите фронтенд:

```bash
php artisan config:clear
php artisan migrate
php artisan migrate:status
npm run build
```

Для импорта и экспорта Excel запланирована **PhpSpreadsheet**. При разработке `.xlsx` её добавляют командой `composer require phpoffice/phpspreadsheet`. После попадания зависимости в `composer.json` и `composer.lock` остальным достаточно `composer install`. Печать A4 можно реализовать печатной страницей браузера. [Установка и форматы PhpSpreadsheet](https://phpspreadsheet.readthedocs.io/en/latest/)

## 8. Запуск и проверка

Запустите локальный сервер из Ubuntu:

```bash
composer run dev
```

В браузере Windows откройте [http://localhost:8000](http://localhost:8000). Должна открыться стартовая страница приложения. Остановка сервера — `Ctrl+C`. Из второго терминала Ubuntu выполните `curl -I http://localhost:8000`. Ожидается успешный ответ или перенаправление на вход.

При наличии соответствующих тестов и скриптов выполните:

```bash
php artisan test
npm run types:check
```

Стандартный тестовый профиль проверенного Starter Kit использует SQLite в памяти. Тесты, проверяющие специфику PostgreSQL, запускайте с отдельной тестовой базой. Имена npm-скриптов в конкретной версии проекта проверяются по `package.json`. [Тестовый профиль Starter Kit](https://github.com/laravel/react-starter-kit/blob/main/phpunit.xml)

При ошибке `could not find driver` проверьте `php --ri pdo_pgsql`. При `Connection refused` проверьте службу и порт через `pg_lsclusters`. При ошибке пароля сначала проверьте вход через `psql`, затем настройки `.env` и выполните `php artisan config:clear`. Если приложение загрузилось, но не видит фронтенд, проверьте вывод `npm run build` и наличие `public/build/manifest.json`.

## 9. Подключение существующего репозитория GitHub

На странице созданного репозитория скопируйте SSH-адрес. SSH-ключ должен быть доступен в Ubuntu, а его публичная часть — добавлена в аккаунт GitHub. [Подключение к GitHub по SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

Сначала определите состояние репозиториев и подставьте настоящий адрес GitHub.

```bash
cd /home/do0b3r/do0b3r/backery
git rev-parse --show-toplevel
ssh -T git@github.com
git ls-remote 'git@github.com:OWNER/REPOSITORY.git'
```

Сообщение `successfully authenticated` означает, что SSH-аутентификация работает, даже если `ssh -T` завершается с кодом `1`. Если `git ls-remote` завершился успешно и ничего не вывел, удалённый репозиторий пуст. Если команда вывела ветки или теги, клонируйте репозиторий в отдельный каталог и перенесите туда нужные локальные файлы после сравнения. Так сохранится существующая история.

Для пустого GitHub-репозитория и папки без локального Git выполните `git init -b main` в корне проекта. Если `git rev-parse --show-toplevel` указал на корень Backery, используйте существующий репозиторий. Перед первым коммитом проверьте `git config user.name` и `git config user.email`. Если значений нет, задайте их для этого репозитория через `git config user.name "Имя"` и `git config user.email "email@example.com"`.

```bash
git remote -v
git remote add origin 'git@github.com:OWNER/REPOSITORY.git'
git remote -v
git status --short --branch
```

Команду `git remote add` выполняйте, только если `origin` отсутствует. При уже настроенном `origin` сверьте его адрес с адресом проекта. Для первого коммита, пока есть только документация:

```bash
git add README.md INSTALL.md AGENTS.md START.md
git diff --cached --stat
git commit -m "Add project documentation"
git push -u origin main
```

Если используете другую ветку, подставьте её имя. Когда добавляете приложение, проверьте, что `.env`, `vendor/` и `node_modules/` игнорируются, командой `git check-ignore -v .env vendor/ node_modules/`. Перед коммитом просмотрите список подготовленных файлов. Локальные ключи, пароли и рабочие Excel-файлы с данными пекарни храните вне Git. [Подключение локального репозитория к GitHub](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)
