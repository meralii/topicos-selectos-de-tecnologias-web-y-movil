# GitHub Actions: Guia Rapida


---

## Proposito Principal (CI/CD)
* **CI (Integracion Continua):** Validar automaticamente que los cambios nuevos en el codigo no rompan el proyecto.
* **CD (Entrega/Despliegue Continuo):** Empaquetar, preparar o publicar nuevas versiones de forma automatica.

---

## Arquitectura y Flujo de Ejecucion

```text
[ Evento ] --> [ Workflow ] --> [ Job(s) ] --> [ Steps ] --> [ Resultado ]
```

1. **Event (Evento):** El disparador que inicia todo (ej. `push`, `pull_request` o ejecucion manual).
2. **Workflow:** Archivo de configuracion en formato YAML que define que hacer y cuando.
3. **Job (Trabajo):** Conjunto de tareas que se ejecutan en un mismo entorno (pueden correr en paralelo o en secuencia).
4. **Runner:** El servidor virtual (Linux, Windows, macOS) o propio donde corre el *Job*.
5. **Step (Paso):** Cada instruccion o comando individual dentro de un *Job*.
6. **Action:** Bloques de codigo reutilizables para tareas comunes (como clonar el repositorio o configurar Node/Python).

---

## Ubicacion en el Repositorio

GitHub detecta automaticamente cualquier archivo `.yml` o `.yaml` guardado en la siguiente ruta:

```text
tu-repositorio/
└── .github/
    └── workflows/
        └── ci.yml
```

---

## Sintaxis YAML Esencial

### Estructura y Disparadores
* **`name`**: Nombre visible del workflow en la pestana *Actions*.
* **`on`**: Evento(s) que detonan la ejecucion.
* **`jobs`**: Agrupa todos los trabajos que se van a realizar.
* **`runs-on`**: Define el sistema operativo del *runner* (ej. `ubuntu-latest`).

### Pasos y Ejecucion
* **`steps`**: Lista ordenada de acciones o comandos dentro de un *Job*.
* **`uses`**: Invoca una *Action* existente de la comunidad o de GitHub.
* **`run`**: Ejecuta comandos directamente en la terminal del *runner*.
* **`with`**: Envia parametros de entrada a una *Action*.

### Variables, Control y Avanzado
* **`env`**: Declara variables de entorno.
* **`secrets`**: Accede de forma segura a contrasenas, tokens o llaves privadas.
* **`if`**: Condicional para ejecutar un paso o trabajo solo si se cumple una regla.
* **`needs`**: Crea dependencias para que un *Job* espere a que otro termine con exito.
* **`strategy.matrix`**: Ejecuta el mismo *Job* multiples veces combinando distintas versiones o sistemas.

> **Tip:** Usa la sintaxis `${{ ... }}` para evaluar expresiones, leer variables o acceder al contexto de GitHub.

---

## Casos de Uso Comunes

| Categoria | Ejemplos de automatizacion |
| :--- | :--- |
| **Desarrollo (CI)** | Instalar dependencias, correr tests, aplicar linters y compilar. |
| **Despliegue (CD)** | Subir aplicaciones a servidores, contenedores o servicios en la nube. |
| **Entregables** | Generar y guardar **Artifacts** (APK, ZIP, reportes) o publicar **Releases**. |
| **Seguridad** | Escanear vulnerabilidades en el codigo y en las dependencias. |
| **Operaciones** | Tareas programadas (*cron jobs*), integracion con Docker, APIs, BD o IA. |

---

## Buenas Practicas y Reglas Clave

* **Separacion de archivos:** El codigo y los `.yml` viven en Git; los binarios o compilados van en **Artifacts** o **Releases** (no satures el historial del repo).
* **Entornos efimeros:** Los *runners* en la nube se destruyen al terminar el *Job*; nada persiste entre ejecuciones a menos que lo guardes explicitamente.
* **Cero credenciales expuestas:** Usa siempre **Secrets**; nunca escribas tokens ni contrasenas en texto plano dentro del YAML.
* **No es un hosting:** Sirve para ejecutar tareas finitas, no para mantener un servidor activo 24/7.

---
*Con GitHub Actions defines **que, cuando y en que orden** se ejecutan tus procesos, logrando entregas de software automatizadas y consistentes.*