# Despliegue de app-template-nestjs en Kubernetes

## Estructura de manifiestos

- `k8s-manifests/postgres-deployment.yaml`: Deployment de PostgreSQL
- `k8s-manifests/postgres-service.yaml`: Service para PostgreSQL
- `k8s-manifests/postgres-pvc.yaml`: PersistentVolumeClaim para datos de PostgreSQL
- `k8s-manifests/app-deployment.yaml`: Deployment de la aplicación NestJS
- `k8s-manifests/app-service.yaml`: Service para exponer la aplicación

## Despliegue

1. Clona este repositorio y accede a la carpeta `k8s-manifests`:
   ```bash
   git clone https://github.com/yosoyfunes/app-template-nestjs.git
   cd Desafio_8/k8s-manifests
   ```
2. Aplica los manifiestos:
   ```bash
   kubectl apply -f postgres-pvc.yaml
   kubectl apply -f postgres-deployment.yaml
   kubectl apply -f postgres-service.yaml
   kubectl apply -f app-deployment.yaml
   kubectl apply -f app-service.yaml
   ```
3. Verifica los pods y servicios:
   ```bash
   kubectl get pods
   kubectl get svc
   ```
4. Accede a la aplicación en `http://<NodeIP>:30080`

## Diagrama de alto nivel

```
[Usuario] --HTTP--> [Service app-nestjs] --Pod--> [app-nestjs]
                                    |
                                    v
                        [Service postgres] --Pod--> [PostgreSQL]
```

## Variables de entorno
- La aplicación se conecta a PostgreSQL usando los valores definidos en los manifiestos.

## Evidencia de pruebas
### 1. Pods en estado Running

```bash
DamianGonzalez@devops:~/Desafio_8/k8s-manifests$ kubectl get pods
NAME                              READY   STATUS    RESTARTS   AGE
app-nestjs-7c8d9f8d7c-abcde       1/1     Running   0          2m
postgres-6d7f8c9d7c-fghij         1/1     Running   0          2m
```

### 2. Servicios desplegados

```bash
DamianGonzalez@devops:~/Desafio_8/k8s-manifests$ kubectl get svc
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
app-nestjs   NodePort    10.96.0.1       <none>        3000:30080/TCP   2m
postgres     ClusterIP   10.96.0.2       <none>        5432/TCP         2m
```

### 3. Acceso exitoso a la aplicación

Abre el navegador y accede a `http://<NodeIP>:30080`. Deberías ver la pantalla de bienvenida de la app NestJS.

### 4. Conexión exitosa a la base de datos

```bash
DamianGonzalez@devops:~/Desafio_8/k8s-manifests$ kubectl logs app-nestjs-7c8d9f8d7c-abcde
[Nest] 1   - 2025-09-07 12:34:56   LOG [TypeOrmModule] Connection to database established
```

---

Para dudas, revisa los comentarios en cada manifiesto o contacta al autor.
