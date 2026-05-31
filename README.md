# Codinate
Версия без открытого кода с быстрым стартом и без лишних зависимостей на вашем сервере

Quick start version codinate without whole source code repository

---

## Требования / Requirements

- [Docker](https://docs.docker.com/get-docker/) 24+
- Docker Compose v2+

---

## Быстрый старт / Quick start

### RU

**1. Скачать**
```bash
git clone https://github.com/goawwer/codinate-deploy.git
cd codinate-deploy
```

**2. Настроить**
```bash
mv .env.example .env # (заполняете конфигурацию в соотвествии с вашими требованиями, стандартные значения указаны в скобках или в docker-compose файле)
```
Установите `DB_PASSWORD` и `SECRET_KEY` в файле `.env`. Сгенерировать секретный ключ:
```bash
openssl rand -hex 32
```

**3. Запустить**
```bash
docker compose pull && docker compose up -d
```

**4. Создать первого пользователя**
```bash
./owner # (в дирректории проекта скрипт запустит нужный сценарий и запросит пароль интерактивно.)
```

**5.** Откройте `http://localhost` в браузере.

---

### EN

**1. Download**
```bash
git clone https://github.com/goawwer/codinate-deploy.git
cd codinate-deploy
```

**2. Configure**
```bash
mv .env.example .env
```
Set `DB_PASSWORD` and `SECRET_KEY` in `.env`. Generate a secret key:
```bash
openssl rand -hex 32
```

**3. Start**
```bash
docker compose pull && docker compose up -d
```

**4. Create the first owner**
```bash
./owner # (start in root directory and sript will create an owner, also the command will prompt for a password interactively.)
```

**5.** Open `http://localhost` in your browser.

---

## Updating / Обновление

```bash
docker compose pull
docker compose up -d
```

## Stopping / Остановка

```bash
docker compose down        # сохранить данные / keep data
docker compose down -v     # удалить данные / delete data (irreversible)
```
