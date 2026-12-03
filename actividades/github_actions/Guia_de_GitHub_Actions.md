# Repositorios y CI/CD Multiplataforma: Guia de Referencia

> **En resumen:** El **repositorio** almacena el codigo, **CI/CD** organiza el flujo de trabajo y los **runners** son las maquinas que ejecutan y compilan la aplicacion. La compilacion multiplataforma no es exclusiva de GitHub; cualquier plataforma puede lograrlo si cuenta con el entorno y los SDK adecuados.

---

## Plataformas y Herramientas Principales

### Opciones Integradas (Repositorio + CI/CD)
* **GitHub:** Aloja el codigo en *GitHub Repositories* y automatiza mediante *GitHub Actions*.
* **GitLab:** Utiliza *GitLab Repositories* junto con su motor nativo *GitLab CI/CD*.
* **Bitbucket:** Combina *Bitbucket Repositories* con *Bitbucket Pipelines*.
* **Azure DevOps:** Integra *Azure Repos* y *Azure Pipelines*.
* **Gitea / Forgejo:** Alternativas autohospedadas que operan con Actions o runners propios.

### Herramientas Externas
* **Jenkins y CircleCI:** Motores independientes de automatizacion que se conectan a repositorios alojados en cualquiera de las plataformas anteriores.

---

## Entornos de Compilacion (Runners)

La automatizacion corre sobre servidores virtuales o fisicos llamados **runners** (o agentes). Cada sistema operativo destino exige un entorno especifico:

* **Windows** -> Requiere un *Runner Windows*.
* **Linux** -> Requiere un *Runner Linux*.
* **macOS** -> Requiere un *Runner macOS*.
* **Android** -> Funciona en *Linux, Windows o macOS* que tengan instalados **Android SDK** y **JDK**.
* **iOS** -> Exige obligatoriamente **macOS con Xcode** (sin importar que plataforma o herramienta de CI/CD uses).

> **Nota sobre infraestructura propia:** Si el proveedor en la nube no ofrece el entorno que necesitas, puedes vincular tu propia maquina fisica o virtual configurando un **self-hosted runner**.

---

## Flujo Tipico de un Pipeline

```text
[ Evento ] -> [ Entorno ] -> [ Pruebas ] -> [ Compilacion ] -> [ Entrega ]
```

* **Deteccion:** Se dispara el flujo ante una accion en el repositorio (como un `push` o un *Pull Request*).
* **Preparacion:** El runner clona el codigo fuente y configura el entorno de trabajo.
* **Validacion:** Se instalan las dependencias del proyecto y se ejecutan las pruebas automatizadas.
* **Construccion:** Se compila la aplicacion especificamente para el sistema operativo destino.
* **Almacenamiento:** Los ejecutables generados se guardan como **Artifacts** o se publican en **Releases** (nunca se suben directamente al historial de Git).

*Nota: Para distribuir en tiendas oficiales como App Store o Google Play, se deben anadir pasos extra para firmar el paquete y gestionar certificados y credenciales.*

---

## Criterios para Elegir Plataforma

| Perfil o Necesidad | Recomendacion |
| :--- | :--- |
| **Proyectos personales y aprendizaje** | **GitHub + Actions** por su facilidad de uso y comunidad. |
| **Ecosistema todo-en-uno robusto** | **GitLab** por su integracion nativa y completa de CI/CD. |
| **Equipos que usan Jira / Trello** | **Bitbucket** por su conexion directa con herramientas Atlassian. |
| **Desarrollo en .NET y nube Microsoft** | **Azure DevOps** por su compatibilidad nativa. |
| **Control total e infraestructura propia** | **Gitea o Forgejo** para autohospedar tus repositorios. |
| **Flujos desacoplados del repositorio** | **Jenkins o CircleCI** para conectar multiples fuentes de codigo. |