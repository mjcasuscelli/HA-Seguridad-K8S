Despliegue de la aplicacion en 3 capas de un cluster Kubernetes.


## Contenido
1. **Config & Secrets:** Variables de entorno y contraseñas cifradas. (01-secrets-config.yaml)
2. **Database:** Despliegue de Postgres con sistema de archivos Read-Only. (02-database.yaml)
3. **API:** Lógica de negocio conectada a la DB. (03-api.yaml)
4. **Frontend:** Servidor Nginx expuesto vía NodePort. (04-frontend.yaml)

## Instrucciones de Despliegue

### 1. Aplicar los manifiestos
Ejecute el siguiente comando para crear todos los recursos en su clúster:

```bash
kubectl apply -f .
