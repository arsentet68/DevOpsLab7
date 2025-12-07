# ФИТ-2024 НМ. Полынский Арсений. DevOps. ЛР7
## Установка docker (.io)
```
sudo apt install docker.io
sudo usermod -aG docker $(whoami)
```
<img width="845" height="271" alt="image" src="https://github.com/user-attachments/assets/28e5747f-1f2d-4a02-9657-fa8859b38abe" />
<img width="737" height="205" alt="image" src="https://github.com/user-attachments/assets/0fc5e4e5-9174-4fb6-9615-f8c814110022" />

## Структура каталога
<img width="356" height="188" alt="image" src="https://github.com/user-attachments/assets/e2261438-e642-4387-9c53-1f43d8b34ab6" />

## Готовим индексную страницу
```
<!DOCTYPE html>
<html>
    <head>
        <title>
            DevOps Course 2024
        </title>
    </head>
    <body> 
        DevOps Course 2024!
    </body>
</html>
```

## Готовим конфиг nginx
```
# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;

        root /var/www/html;

        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                try_files $uri $uri/ =404;
        }
}
```

## Готовим dockerfile
```
FROM nginx

ADD ./index.html /var/www/html/index.html
ADD ./nginx-conf/nginx.conf /etc/nginx/conf.d/default.conf

RUN /usr/sbin/nginx -t

STOPSIGNAL SIGTERM

CMD ["nginx", "-g", "daemon off;"]
```

```
# Собираем образ
sudo docker build -t nginx-server ./nginx

# Создаем и запускаем контейнер
sudo docker run -d --name nginx-cont -p 54321:80 --restart unless-stopped nginx-server

# Проверяем список контейнеров
sudo docker ps -s

curl 127.0.0.1:54321
sudo docker logs -n 10 nginx-cont
```

# Готовим скрипт запуска
```
#!/bin/bash -x

# Удаляем старый контейнер, если есть
docker stop nginx-cont
docker rm nginx-cont

# Собираем образ
docker build -t devops/nginx-server ./nginx

# Создаем и запускаем контейнер
docker run -d --name nginx-cont -p 54321:80 \
    --restart unless-stopped \
    devops/nginx-server

# Проверяем
docker ps -a
sleep 5
curl 127.0.0.1:54321
docker logs -n 10 nginx-cont
```

# Проверка
<img width="1517" height="909" alt="image" src="https://github.com/user-attachments/assets/c6d089d1-a07e-4704-9279-0ad819fa68df" />
<img width="826" height="204" alt="image" src="https://github.com/user-attachments/assets/23698a45-5db9-4823-87bf-ee04178b04dd" />
