## server
```
# внешний IP адрес сервера и порт демона openvpn (для соединений с клиентами)
local x.x.x.x
port 5352

# Схема работы
proto tcp  #можно proto udp - скорость передачи выше, надежность хромает...
dev tun #тип интерфейса демона, можно ещё dev tap. в кратце - L2 и L3  в модели сети DOD. ртфм и вики

# Сертификаты которые мы сгенерировали ранее
ca ca.crt
cert server.crt
key server.key
dh dh1024.pem

# Тип шифрования пакетов
# Вывод всех методов шифрования трафика "openvpn --show-ciphers"
cipher AES-256-CBC
#cipher BF-CBC        # Blowfish (default)

duplicate-cn #если хотим разрешить доступ по одному сертификату с разных устройств, иначе матерится.

# Подсеть для клиентов
ifconfig-pool-persist /etc/openvpn/ipp.txt #тут пишутся выданные адреса
server 192.168.71.0 255.255.255.0 #впн подсеть
push "route 192.168.70.0 255.255.255.0" #пушим роут клинтам
push "dhcp-option DNS 8.8.8.8" #пушим днс клиентам
push "dhcp-option WINS 192.168.70.250" #пушим винс клиентам
#push "dhcp-option DOMAIN my.domain"
# Устанавливаем шлюз по-умолчанию и прописываем DNS (для раздачи интернета).

#push "redirect-gateway def1 bypass-dhcp" # Нам это не нужно. Комментируем

# Настройки логов
log /var/log/openvpn/system.log
status /var/log/openvpn/status.log

# Настройки
client-to-client # разрешаем взаимодействие между клиентами, если надо
keepalive 10 30 #пинг каждые 10 сек, реконнект через 30 сек, если нет пинга
comp-lzo no #сжатие трафика отключено, если надо comp-lzo yes 
persist-key #не помню че за 
persist-tun #не помню че за
verb 3 # Уровень детализации логов
```

## client
```
remote x.x.x.x 5352
#resolv-retry infinite
client
dev tun
ping 10
comp-lzo no
cipher AES-256-CBC
proto tcp
tls-client
remote-cert-tls server
ca ca.crt
cert client5.crt
key client5.key
verb 3
pull
```