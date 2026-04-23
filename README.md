
## Смена порта SSH

```bash
nano /etc/ssh/sshd_config
```

```
# Найти и изменить:
Port 2222   # любой порт выше 1024
```

```bash
# Применить
systemctl restart sshd

# Не закрывайте текущую сессию!
# Сначала проверьте в новой вкладке:
ssh -p 2222 user@server
```

```bash
# Открыть новый порт в файрволе
ufw allow 2222/tcp
ufw delete allow 22/tcp   # только после успешной проверки
```

---

## Аутентификация по сертификату

**На локальной машине:**
```bash
# Генерируем ключ если нет
ssh-keygen -t ed25519 -C "my-server-key"

# Копируем публичный ключ на сервер
ssh-copy-id -p 2222 user@server
# или вручную:
cat ~/.ssh/id_ed25519.pub
# вставить в ~/.ssh/authorized_keys на сервере
```

**На сервере — отключаем парольный вход:**
```bash
nano /etc/ssh/sshd_config
```

```
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin prohibit-password  # root только по ключу
AuthorizedKeysFile .ssh/authorized_keys
```

```bash
systemctl restart sshd
```

---

⚠️ Убедитесь что вход по ключу работает **до** отключения пароля — иначе потеряете доступ к серверу.
