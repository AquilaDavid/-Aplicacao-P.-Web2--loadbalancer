# Load Balancer com Nginx + ReactJS

Projeto desenvolvido para a disciplina de Programação Web 2.

## Objetivo

Implementar um **Load Balancer utilizando Nginx** com:

- 5 nós (containers)
- Algoritmo Round Robin
- Aplicação ReactJS
- Docker
- Configuração via volumes do host
- Encaminhamento do IP do cliente para os nós

---

## Estrutura do projeto

```bash
meu-projeto-web2-loadbalancer/
│
├── dist/
├── nginx.conf
├── default.conf
└── README.md
```

---

## Build da aplicação React

Dentro do projeto React:

```bash
npm install
npm run build
```

Copiar a pasta build para este projeto.

---

## Arquivo nginx.conf

```nginx
worker_processes auto;

events {
    worker_connections 1024;
}

http {

    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    sendfile on;
    keepalive_timeout 65;

    include /etc/nginx/conf.d/default.conf;
}
```

---

## Arquivo default.conf

```nginx
upstream react_nodes {

    server react1:80;
    server react2:80;
    server react3:80;
    server react4:80;
    server react5:80;
}

server {

    listen 80;

    location / {

        proxy_pass http://react_nodes;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## Criar rede Docker

```bash
docker network create react-net
```

---

## Subir os 5 nós

Exemplo:

```bash
docker run -d --name react1 --network react-net -v $(pwd)/build:/usr/share/nginx/html nginx
docker run -d --name react2 --network react-net -v $(pwd)/build:/usr/share/nginx/html nginx
docker run -d --name react3 --network react-net -v $(pwd)/build:/usr/share/nginx/html nginx
docker run -d --name react4 --network react-net -v $(pwd)/build:/usr/share/nginx/html nginx
docker run -d --name react5 --network react-net -v $(pwd)/build:/usr/share/nginx/html nginx
```

---

## Subir o Load Balancer

```bash
docker run -d --name nginx-lb --network react-net -p 8080:80 -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf -v $(pwd)/default.conf:/etc/nginx/conf.d/default.conf nginx
```

---

## Teste

Abrir:

```bash
http://localhost:8080
```

Ver logs:

```bash
docker logs react1
docker logs react2
docker logs react3
docker logs react4
docker logs react5
```

---

## Resultado

O Nginx distribui as requisições entre os 5 containers usando **Round Robin**, mantendo a aplicação React disponível e repassando o IP do cliente através dos headers configurados.
