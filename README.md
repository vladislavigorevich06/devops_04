

***

```markdown
# Лабораторная работа L04: Основы Ansible

## Цель работы

Изучить основы системы управления конфигурациями Ansible. Научиться создавать инвентарь, писать плейбуки, использовать роли и проверять идемпотентность.

## Структура проекта

  * `inventory.ini` — инвентарный файл (список хостов).
  * `playbook.yml` — главный сценарий.
  * `index.html` — файл для веб-сервера.
  * `roles/nginx/` — роль, в которой описаны задачи (`tasks`) и обработчики (`handlers`).

## Ход выполнения

### 1. Установка Ansible

Ansible установлен из официальных репозиториев в среде Ubuntu.
<img width="974" height="187" alt="image" src="https://github.com/user-attachments/assets/01b85c9a-4c2d-454f-b8f9-e592bb2eef7c" />


### 2. Настройка прав sudo

Для того чтобы Ansible мог выполнять задачи от имени суперпользователя без таймаутов, пользователю были выданы права NOPASSWD:
```bash
echo "admin1 ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/ansible-nopasswd
sudo chmod 0440 /etc/sudoers.d/ansible-nopasswd
```


### 3. Первый запуск плейбука

Выполнена команда `ansible-playbook -i inventory.ini playbook.yml`. Nginx установлен, файл скопирован. 
<img width="974" height="220" alt="image" src="https://github.com/user-attachments/assets/3caa4922-4114-4458-92c8-04921eaa3da4" />


### 4. Проверка идемпотентности

При повторном запуске изменений нет (`changed=0`). 
<img width="974" height="199" alt="image" src="https://github.com/user-attachments/assets/7b1eb4e9-29ed-4111-8919-4f668d3a18d5" />


### 5. Результат
<img width="974" height="143" alt="image" src="https://github.com/user-attachments/assets/e11bb74a-4165-4d22-9b74-ee1989ba050e" />


Сайт доступен по адресу `http://localhost`. На странице отображается текст "It works! Ubuntu + Ansible + Nginx".
```
