Шаг 1: Очистка от старых конфликтующих настроек
Сначала удалим всё, что мешает:

bash
# Удаляем переменную окружения
unset NPM_CONFIG_PREFIX

# Удаляем проблемную настройку из .npmrc
npm config delete prefix 2>/dev/null || true

# Проверяем, нет ли nvm (если есть - временно отключим)
which nvm > /dev/null && nvm deactivate 2>/dev/null || true
Шаг 2: Скачиваем Node.js бинарники
Идём на [официальный сайт Node.js](https://nodejs.org/) или используем wget:

bash
# Создаём директорию для установки
mkdir -p /opt/goinfre/kindlyfr/nodejs

# Скачиваем последнюю LTS версию (замените версию при необходимости)
cd /tmp
wget https://nodejs.org/dist/v20.11.0/node-v20.11.0-linux-x64.tar.xz

# Или если wget нет, можно curl:
curl -O https://nodejs.org/dist/v20.11.0/node-v20.11.0-linux-x64.tar.xz
Если нет интернета или wget/curl: скачайте архив на другой машине и перенесите через USB или scp.

Шаг 3: Распаковываем в нужную директорию
bash
# Распаковываем архиватор (если нет - установите через пакетный менеджер вашей ОС)
tar -xf node-v20.11.0-linux-x64.tar.xz -C /opt/goinfre/kindlyfr/nodejs --strip-components=1

# Проверяем, что распаковалось
ls -la /opt/goinfre/kindlyfr/nodejs/bin/
# Должны увидеть: node, npm, npx
Шаг 4: Добавляем в PATH (навсегда)
Откройте ваш файл настроек оболочки:

Для bash:

bash
echo 'export PATH="/opt/goinfre/kindlyfr/nodejs/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
Для zsh (macOS):

bash
echo 'export PATH="/opt/goinfre/kindlyfr/nodejs/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
Шаг 5: Проверяем работу
bash
# Проверяем, что используется правильный путь
which node
# Должно показать: /opt/goinfre/kindlyfr/nodejs/bin/node

which npm
# Должно показать: /opt/goinfre/kindlyfr/nodejs/bin/npm

# Проверяем версии
node --version
npm --version
Шаг 6: Настраиваем npm (важно!)
Чтобы npm не пытался писать в системные директории, настроим его на использование вашей папки:

bash
# Настраиваем глобальную директорию для пакетов npm
npm config set prefix /opt/goinfre/kindlyfr/nodejs

# Проверяем настройки
npm config get prefix
# Должно показать: /opt/goinfre/kindlyfr/nodejs

# Убеждаемся, что конфликтующая переменная не установлена
npm config get prefix | grep -v "npm-global"