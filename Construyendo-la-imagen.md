Si se desea agregar algo a la imagen de Guaraní lo mejor es utilizar los builds de docker-compose. Para hacer esto hay que
reemplazar la línea **image: siutoba/docker-guarani** por **build: .**. Esto hará que docker-compose genere la imagen a partir
del **Dockerfile** en lugar de bajarla. Para que se vayan impactando los cambios hay que ejecutar el siguiente comando para
forzar la regeneración de la imagen:

```
sudo docker-compose build
```
