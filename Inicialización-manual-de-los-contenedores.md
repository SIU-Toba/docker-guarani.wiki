Los contenedores se pueden correr manualmente sin la necesidad de docker-compose ejecutando los siguientes comandos:

```
sudo docker run --name pg_data -v /var/lib/postgresql/data postgres:9.4 true
```

```
sudo docker run -i -t --name pg -e POSTGRES_PASSWORD=postgres -e POSTGRES_USER=postgres postgres:9.4
```

```
sudo docker run -i -t --name web -e TOBA_ID_DESARROLLADOR=<ID> -p "3000:80" --link pg:pg -v <PATH A GESTION>:/var/local/gestion siutoba/docker-guarani
```
