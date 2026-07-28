# Vector Role
Ansible роль для установки и настройки [Vector](https://vector.dev/) — агента сбора и маршрутизации логов.

## Требования
  - Ansible >= 2.9
  - ОС: CentOS 7/8
    
## Переменные

  | Переменная | Описание | Значение по умолчанию |
  |---|---|---|
  | vector_version | Версия Vector | 0.21.1 |
  | vector_install_dir | Директория установки | /opt/vector |
  | vector_config_dir | Директория конфига | /etc/vector |
  | vector_config_file | Имя файла конфига | vector.yml |

## Шаблоны

  - vector.yml.j2 — конфиг Vector (источники логов и sink в ClickHouse)
  - vector.service.j2 — systemd unit файл

## Пример использования

  ```yaml
  - name: Install Vector
    hosts: vector
    roles:
      - role: vector-role
'''

## Зависимости

 Нет

## Лицензия

 MIT
