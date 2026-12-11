# ClickHouse + Vector + Lighthouse

Проект Ansible для развёртывания централизованного сбора логов:

- **ClickHouse** — хранение логов (БД `logs`, таблица `vector_logs`);
- **Vector** — агент сбора и доставки логов на хосты группы `vector`;
- **Lighthouse** — веб-интерфейс для просмотра логов в ClickHouse.

Поток данных: приложения → Vector → ClickHouse → Lighthouse.

## Структура проекта

```
.
├── site.yml                                  # основной плейбук (точка входа)
├── requirements.yml                          # зависимости (роли из GitHub)
├── inventory/                                # инвентори (host-файл или директория)
├── tasks/
│   ├── configure_clickhouse_repo.yml         # настройка репозитория ClickHouse
│   └── create_clickhouse_db.yml              # создание БД logs и таблицы vector_logs
└── README.md
```

Роли (`clickhouse`, `vector`, `lighthouse`) после установки лежат в директории из `roles_path` (по умолчанию `./roles`).

## Требования

- Ansible ≥ 2.10 (проверено на версии 2.11+)
- Python 3 на управляющей машине и на целевых хостах
- ОС на целевых хостах: RHEL/CentOS/Oracle Linux (yum/dnf)
- Ansible-пользователь с правами `sudo` (плейбук использует `become: true`)
- Доступ с целевых хостов к `packages.clickhouse.com` и GitHub

## Зависимости (роли)

Роли устанавливаются из внешних репозиториев по описанию в `requirements.yml`:

```yaml
---
roles:
  - src: https://github.com/AlexeySetevoi/ansible-clickhouse.git
    scm: git
    version: "1.13"
    name: clickhouse

  - name: vector
    src: https://github.com/PozdnikinEugene/vector-role.git
    scm: git
    version: main

  - name: lighthouse
    src: https://github.com/PozdnikinEugene/lighthouse-role.git
    scm: git
    version: main
```

Установка:

```bash
ansible-galaxy install -r requirements.yml -p roles/
```

Если роли устанавливались ранее без `-p`, проверьте, куда их положил ansible, или задайте путь в `ansible.cfg`:

```ini
[defaults]
roles_path = ./roles
```

## Инвентори

Пример `inventory/hosts`:

```ini
[clickhouse]
clickhouse-01 ansible_host=10.0.0.10

[vector]
vector-01 ansible_host=10.0.0.11

[lighthouse]
lighthouse-01 ansible_host=10.0.0.12
```

## Как работает плейбук (site.yml)

1. **Install Clickhouse** (группа `clickhouse`, тег `clickhouse`)
   - `pre_tasks`: задача `tasks/configure_clickhouse_repo.yml` перезаписывает `/etc/yum.repos.d/clickhouse.repo` — stable включён, LTS выключен, `gpgcheck=0` (проверка ключа на уровне репозитория `repo_gpgcheck=1` сохранена).
   - Роль `clickhouse` (`AlexeySetevoi/ansible-clickhouse`, v1.13) устанавливает и запускает ClickHouse. Переменные `clickhouse_repo_key`, `clickhouse_repo_url`, `disable_gpg_check` прокидываются в роль.
2. **Create DB and Tables** (группа `clickhouse`, тег `clickhouse`)
   - `tasks/create_clickhouse_db.yml` создаёт базу `logs` и таблицу `logs.vector_logs` через `clickhouse-client`.
   - Идемпотентность на кодах возврата: `82` — база уже существует, `57` — таблица уже существует. `changed` выставляется только при `rc == 0`.
3. **Install and configure Vector** (группа `vector`, тег `vector`) — роль устанавливает Vector и его конфигурацию.
4. **Install and configure Lighthouse** (группа `lighthouse`, тег `lighthouse`) — роль ставит Lighthouse (веб-интерфейс к ClickHouse) и веб-сервер для него.

## Переменные

Задаются в `site.yml` (play *Install Clickhouse*):

| Переменная | Значение по умолчанию | Назначение |
|---|---|---|
| `ch_host` | `packages.clickhouse.com` | хост репозитория ClickHouse |
| `clickhouse_repo_key` | `https://<ch_host>/rpm/lts/repodata/repomd.xml.key` | URL ключа репозитория (для роли) |
| `clickhouse_repo_url` | `https://<ch_host>/rpm/lts` | URL репозитория (для роли) |
| `disable_gpg_check` | `true` | отключение проверки GPG при установке пакетов в роли |

Переменные ролей (`vector`, `lighthouse` и т.д.) смотрите в `roles/<имя>/defaults/main.yml` после установки ролей — их можно переопределить в инвентори или в `group_vars`.

## Запуск

Полный прогон всех плейбуков:

```bash
ansible-playbook -i inventory/hosts site.yml
```

Только ClickHouse (репозиторий + установка + БД):

```bash
ansible-playbook -i inventory/hosts site.yml --tags clickhouse
```

Только Vector:

```bash
ansible-playbook -i inventory/hosts site.yml --tags vector
```

Только Lighthouse:

```bash
ansible-playbook -i inventory/hosts site.yml --tags lighthouse
```

Проверка без изменений на хостах (dry-run):

```bash
ansible-playbook -i inventory/hosts site.yml --check
```

## Проверка результата

База и таблица на хосте ClickHouse:

```bash
clickhouse-client -q "SHOW TABLES FROM logs;"
# ожидаемо: vector_logs
```

Веб-интерфейс Lighthouse — по адресу `http://<IP lighthouse-хоста>/` (порт зависит от настроек роли; по умолчанию в роли — nginx на порту 80).

## Типичные ошибки

- **Не установлены роли** — `ansible-galaxy install -r requirements.yml -p roles/` перед первым запуском.
- **Ошибка при повторном прогоне «create database»** — не должна появляться: коды `82`/`57` обработаны в `failed_when`. Если видите `failed` на этих шагах — проверьте, что ClickHouse запущен (`systemctl status clickhouse-server`).
- **Vector не пишет в ClickHouse** — проверьте конфиг роли Vector (адрес, порт 9000, логин/пароль ClickHouse) и наличие таблицы `logs.vector_logs` на хосте ClickHouse.
