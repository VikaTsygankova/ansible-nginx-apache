# Ansible Deployment Project

Проект для автоматического развертывания веб-серверов Nginx и Apache с помощью Ansible.

## Требования

- Ansible >= 2.9
- Python 3
- SSH доступ к удаленным серверам
- Права sudo на удаленных серверах

## Установка Ansible

### Ubuntu/Debian:
```bash
sudo apt update
sudo apt install ansible -y
```

### macOS:
```bash
brew install ansible
```

### Windows (WSL):
```bash
sudo apt update
sudo apt install ansible -y
```

## Настройка

1. Отредактируйте `inventory.ini` и укажите IP-адреса ваших серверов:
```ini
[webservers]
server1 ansible_host=192.168.1.100 ansible_user=ubuntu
server2 ansible_host=192.168.1.101 ansible_user=ubuntu
```

2. Настройте SSH ключи для доступа к серверам:
```bash
ssh-keygen -t rsa
ssh-copy-id user@server_ip
```

3. При необходимости отредактируйте `ansible.cfg`

## Запуск

### Развертывание всех серверов:
```bash
ansible-playbook playbook.yml
```

### Развертывание только Nginx:
```bash
ansible-playbook playbook.yml --tags nginx
```

### Развертывание только Apache:
```bash
ansible-playbook playbook.yml --tags apache
```

### Проверка без выполнения (dry-run):
```bash
ansible-playbook playbook.yml --check
```

## Проверка работы

### Проверка статуса сервисов:
```bash
ansible webservers -m systemd -a "name=nginx state=started" -b
ansible webservers -m systemd -a "name=apache2 state=started" -b
```

### Проверка через браузер:
- Nginx: http://server_ip:80
- Apache: http://server_ip:8080

### Проверка через curl:
```bash
curl http://server_ip:80
curl http://server_ip:8080
```

## Переменные

Переменные можно переопределить в `playbook.yml` или через `-e`:
```bash
ansible-playbook playbook.yml -e "nginx_port=8080 apache_port=8081"
```

## Troubleshooting

### Проблема с подключением:
```bash
ansible webservers -m ping
```

### Проверка синтаксиса:
```bash
ansible-playbook playbook.yml --syntax-check
```

### Подробный вывод:
```bash
ansible-playbook playbook.yml -v
ansible-playbook playbook.yml -vvv  # Очень подробный
```

