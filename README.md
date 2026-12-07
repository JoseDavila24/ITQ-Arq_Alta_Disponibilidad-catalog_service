# Catalog Service - Unidades 1 y 2

**Servicio de catálogo** para la plataforma e-commerce. Forma parte del proyecto integrador de **Arquitectura de despliegue de alta disponibilidad**.

> [!IMPORTANT]
> **Maestra, por favor revise la carpeta [`resultados/`](resultados/).**
> Ahí están los **logs** de cada ejecución y los **análisis (reportes)** de cada modificación que se le hizo al servicio, ordenados por laboratorio.
> Los **reportes en PDF** de cada práctica están en la columna *Reporte general (PDF)* de la tabla de abajo.
> Para la **Unidad 2** vaya directo a [Resultados de prácticas – Unidad 2](#-resultados-de-prácticas--unidad-2).

---

## 📈 Avance de la práctica

| Laboratorio | Tema | Estado | Evidencia | Reporte general (PDF) |
|---|---|---|---|---|
| **1.1 y 1.2** | Línea base de disponibilidad y patrones de resiliencia | ✅ Terminado | [`resultados/lab 1-1 y 1-2/`](resultados/lab%201-1%20y%201-2/) | [Ver en Google Drive](https://drive.google.com/file/d/1y8-bnx1Fnwae2CYFohO4SeKCTGGPxo3x/view?usp=sharing) |
| **1.3** | Contenerización y despliegue en Kubernetes | ✅ Terminado | [`resultados/lab-1.3/`](resultados/lab-1.3/) | [Ver en Google Drive](https://drive.google.com/file/d/1LX9U26GhOGiUgZDrUVCpQVQI_DKymnCv/view?usp=sharing) |
| **2.1** | Exploración del clúster: Control Plane, Deployments y red de Pods | ✅ Terminado | [`resultados/lab 2-1/`](resultados/lab%202-1/) | [Ver en Google Drive](https://drive.google.com/file/d/1o-mOfKUUfH5HgxSAKEZUt-FrZ6Ove9BV/view?usp=sharing) |
| **2.2** | Despliegue de `inventory-service` con health probes, autocuración y rolling update | ✅ Terminado | [`resultados/lab 2-2/`](resultados/lab%202-2/) | [Ver en Google Drive](https://drive.google.com/file/d/1nJbQIjGmx4k2Dc5ihw7glNHpGc2B9t0p/view?usp=sharing) |
| **2.3** | ConfigMap, Secret, Metrics Server y autoescalado (HPA) | ✅ Terminado | [`resultados/lab 2-3/`](resultados/lab%202-3/) | [Ver en Google Drive](https://drive.google.com/file/d/1wT6N6Qa9QVNx1mr5qaBwV3x1dMqSD31L/view?usp=sharing) |

---

## 🧪 Laboratorio 1.1 y 1.2: Disponibilidad y resiliencia

📄 **Reporte general (PDF en Google Drive):** [Abrir reporte del Lab 1.1 y 1.2](https://drive.google.com/file/d/1y8-bnx1Fnwae2CYFohO4SeKCTGGPxo3x/view?usp=sharing)

📁 **Carpeta de evidencias:** [`resultados/lab 1-1 y 1-2/`](resultados/lab%201-1%20y%201-2/)

### Contenido de la carpeta

```text
resultados/lab 1-1 y 1-2/
├── Logs/                       # Salida de cada ejecución de test-availability.sh (200 solicitudes)
│   ├── availability-baseline.txt
│   ├── availability-modification1.txt
│   ├── availability-modification2.txt
│   ├── availability-modification3.txt
│   └── resilience-sample.txt
└── Reportes individuales/      # Análisis de cada etapa + capturas de logs del servidor
    ├── Reporte de Laboratorio 1.1 Línea Base de Disponibilidad.md
    ├── Reporte de Laboratorio 1.2 Etapa 1.md
    ├── Reporte de Laboratorio 1.2 Etapa 2.md
    ├── Reporte de Laboratorio 1.2 Etapa 3.md
    └── Fragmento de logs del servidor m1.png / m2.png / m3.png
```

### Resumen por modificación

| Etapa | Cambio aplicado | Log | Reporte | Disponibilidad observada |
|---|---|---|---|---|
| Lab 1.1: Línea base | Sin patrones de resiliencia | [`availability-baseline.txt`](resultados/lab%201-1%20y%201-2/Logs/availability-baseline.txt) | [Reporte 1.1](resultados/lab%201-1%20y%201-2/Reportes%20individuales/Reporte%20de%20Laboratorio%201.1%20L%C3%ADnea%20Base%20de%20Disponibilidad.md) | **65.50 %** |
| Lab 1.2: Etapa 1 | `@Timeout(800)` + `@Retry(maxRetries = 2, delay = 150)` | [`availability-modification1.txt`](resultados/lab%201-1%20y%201-2/Logs/availability-modification1.txt) | [Reporte Etapa 1](resultados/lab%201-1%20y%201-2/Reportes%20individuales/Reporte%20de%20Laboratorio%201.2%20Etapa%201.md) | **43.50 %** |
| Lab 1.2: Etapa 2 | + `@Fallback(fallbackMethod = "getCatalogFallback")` | [`availability-modification2.txt`](resultados/lab%201-1%20y%201-2/Logs/availability-modification2.txt) | [Reporte Etapa 2](resultados/lab%201-1%20y%201-2/Reportes%20individuales/Reporte%20de%20Laboratorio%201.2%20Etapa%202.md) | **100.00 %** |
| Lab 1.2: Etapa 3 | + `@CircuitBreaker(requestVolumeThreshold = 10, failureRatio = 0.7, delay = 5000)` | [`availability-modification3.txt`](resultados/lab%201-1%20y%201-2/Logs/availability-modification3.txt) | [Reporte Etapa 3](resultados/lab%201-1%20y%201-2/Reportes%20individuales/Reporte%20de%20Laboratorio%201.2%20Etapa%203.md) | **100.00 %** |

Además, [`resilience-sample.txt`](resultados/lab%201-1%20y%201-2/Logs/resilience-sample.txt) contiene una muestra adicional con todos los patrones activos.

> Formato de cada línea de log: `NNN <código_http> <tiempo_total> <cuerpo_respuesta>`.
> Las respuestas `DEGRADED_CACHE` son HTTP 200 servidas por el fallback (datos en caché).

---

## 🧪 Laboratorio 1.3: De Docker a Kubernetes Local

📄 **Reporte general (PDF en Google Drive):** [Abrir reporte del Lab 1.3](https://drive.google.com/file/d/1LX9U26GhOGiUgZDrUVCpQVQI_DKymnCv/view?usp=sharing)

🐳 **Imagen en Docker Hub:** [`22140248/catalog-service:1.0.0`](https://hub.docker.com/repository/docker/22140248/catalog-service/general)

📁 **Carpeta de evidencias:** [`resultados/lab-1.3/`](resultados/lab-1.3/)

### Contenido de la carpeta

```text
resultados/lab-1.3/
├── Reporte de Laboratorio 1.3.md   # Mini reporte: pasos, resultados y conclusión
├── terminal1                       # Salida: build Maven, podman build/push/pull, kubectl apply/get, port-forward
└── terminal2                       # Salida: pruebas con curl a los endpoints y kubectl describe pod
```

### Resumen

| Paso | Acción | Resultado |
|---|---|---|
| 1 | Compilación con Maven | `BUILD SUCCESS` |
| 2 | `podman build` de la imagen | `docker.io/22140248/catalog-service:1.0.0` (484 MB) |
| 3 | `podman push`, borrado local y `podman pull` | Mismo ID de imagen (`9ef9fe52cbb9`) descargado desde Docker Hub |
| 4 | `kubectl apply` de [`k8s/01-deployment.yaml`](catalog-service/k8s/01-deployment.yaml) y [`k8s/02-service.yaml`](catalog-service/k8s/02-service.yaml) | Deployment `1/1`, pod `Running` con **0 reinicios**, Service `ClusterIP` en 8080 |
| 5 | `port-forward` + `curl` a `/v1/products`, `/health`, `/ready`, `/live` | Todos responden `SUCCESS` / `UP` |
| 6 | `kubectl describe pod` | Imagen descargada desde Docker Hub; pod `Ready: True` con probes activas; 2 fallas aisladas de `/ready` (503), esperadas por la simulación del 5 % |
| 7 | Limpieza: `kubectl delete` del Deployment y el Service, `kind delete cluster` y `podman logout` | Recursos y clúster eliminados; la imagen sigue disponible en Docker Hub |

👉 Detalle completo en el [mini reporte del Lab 1.3](resultados/lab-1.3/Reporte%20de%20Laboratorio%201.3.md).

---

## 🎓 Resultados de prácticas – Unidad 2

Entorno usado en las tres prácticas: clúster local **Kind** con **Podman** (`lab-k8s`), **Kubernetes v1.37**.

| Práctica | Qué se demostró | Reporte (PDF en Google Drive) | Evidencias (terminal) |
|---|---|---|---|
| **2.1** | Inspección del **Control Plane**, ciclo de vida de un **Deployment** y **red plana entre Pods** | [Abrir reporte del Lab 2.1](https://drive.google.com/file/d/1o-mOfKUUfH5HgxSAKEZUt-FrZ6Ove9BV/view?usp=sharing) | [`resultados/lab 2-1/`](resultados/lab%202-1/) |
| **2.2** | Despliegue de `inventory-service` con **health probes**, **autocuración**, **rolling update sin downtime** y **rollback** | [Abrir reporte del Lab 2.2](https://drive.google.com/file/d/1nJbQIjGmx4k2Dc5ihw7glNHpGc2B9t0p/view?usp=sharing) | [`resultados/lab 2-2/`](resultados/lab%202-2/) |
| **2.3** | **ConfigMap/Secret**, **Metrics Server** y **HPA** escalando de **2 a 6 réplicas** bajo carga | [Abrir reporte del Lab 2.3](https://drive.google.com/file/d/1wT6N6Qa9QVNx1mr5qaBwV3x1dMqSD31L/view?usp=sharing) | [`resultados/lab 2-3/`](resultados/lab%202-3/) |

### 🧪 Laboratorio 2.1: Exploración del clúster

📄 **Reporte (PDF en Google Drive):** [Abrir reporte del Lab 2.1](https://drive.google.com/file/d/1o-mOfKUUfH5HgxSAKEZUt-FrZ6Ove9BV/view?usp=sharing)

Se inspeccionaron los componentes del **Control Plane**, se siguió el **ciclo de vida de un Deployment** (creación, escalado y eliminación de Pods) y se comprobó que la **red es plana**: cualquier Pod puede comunicarse con otro directamente por su IP.

```text
resultados/lab 2-1/
└── t1      # Salida de la terminal: creación del clúster, kubectl get nodes / cluster-info, Deployment y pruebas de red
```

### 🧪 Laboratorio 2.2: Despliegue resiliente de `inventory-service`

📄 **Reporte (PDF en Google Drive):** [Abrir reporte del Lab 2.2](https://drive.google.com/file/d/1nJbQIjGmx4k2Dc5ihw7glNHpGc2B9t0p/view?usp=sharing)

🐳 **Imagen en Docker Hub:** `22140248/inventory-service` (versiones `1.0.0` y `1.1.0`) · 📦 **Manifiestos:** [`inventory-service/k8s/`](inventory-service/k8s/)

Se desplegó `inventory-service` con **liveness/readiness probes**; al borrar un Pod, Kubernetes lo **recreó solo (autocuración)**; se actualizó de `1.0.0` a `1.1.0` con un **rolling update** mientras un generador de carga hacía peticiones cada segundo, **sin downtime**, y después se hizo **rollback** a la versión anterior.

```text
resultados/lab 2-2/
├── t1      # Terminal principal: build/push de la imagen con Podman, kubectl apply, describe y rollout
├── t2      # kubectl get pods --watch durante la prueba de autocuración
├── t3      # Generador de carga (load-gen) contra /v1/inventory y rollback con kubectl rollout undo
├── t4      # kubectl get pods --watch durante el rolling update
└── t5      # kubectl set image a 1.1.0 y kubectl rollout status
```

### 🧪 Laboratorio 2.3: Configuración externa y autoescalado

📄 **Reporte (PDF en Google Drive):** [Abrir reporte del Lab 2.3](https://drive.google.com/file/d/1wT6N6Qa9QVNx1mr5qaBwV3x1dMqSD31L/view?usp=sharing)

📦 **Manifiestos:** [`config-secrets.yaml`](inventory-service/k8s/config-secrets.yaml) · [`deployment-service.yaml`](inventory-service/k8s/deployment-service.yaml) · [`hpa.yaml`](inventory-service/k8s/hpa.yaml) · [`load-generator.yaml`](inventory-service/k8s/load-generator.yaml)

La configuración del servicio se sacó a un **ConfigMap** y un **Secret**; se instaló el **Metrics Server** para leer el consumo de CPU y se creó un **HPA** (mín. 2, máx. 6 réplicas, objetivo 50 % de CPU). Bajo carga, el HPA **escaló de 2 a 4 y luego a 6 réplicas**.

```text
resultados/lab 2-3/
├── t1      # Terminal principal: ConfigMap/Secret, Metrics Server, HPA y kubectl describe hpa
├── t2      # kubectl get pods --watch mostrando la creación de nuevas réplicas
└── t3      # Logs del generador de carga (inventory-load-gen)
```
