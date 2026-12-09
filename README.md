# examen_git_2026
# Examen práctico individual: Control de versiones con Git y GitHub sobre un proyecto Java

**Módulo:** Entornos de Desarrollo (1.º CFGS Desarrollo de Aplicaciones Web)  
**Duración orientativa:** 60–90 minutos  
**Herramientas:** Git instalado, cuenta personal de GitHub, terminal Git (Git Bash o terminal Linux/Bash) y el proyecto Snake1

## 1. Objetivo de la prueba

Demostrar autonomía en el uso de **Git** desde la terminal y en la publicación de código en **GitHub** aplicando el flujo de trabajo básico sobre uno de tus proyectos Java existentes: inicializar el repositorio, registrar cambios en la rama principal, trabajar de forma aislada en ramas, fusionar cambios en la rama principal, vincular el repositorio local con GitHub y subir el resultado.

---

## 2. Preparación previa (5 minutos)

1. Abre tu terminal (**Git Bash** o terminal **Bash de Linux**) y comprueba que Git está disponible:

```bash
git --version
```

2. Verifica o configura tu identidad en Git (si no lo tienes configurado ya):

```bash
git config --global user.name "Tu Nombre y Apellidos"
git config --global user.email "tu.correo@ejemplo.com"
```

3. Descarga desde Github, desde la cuenta del profesor @andresalcarazrey **el proyecto git@github.com:andresalcarazrey/ejemplo_libgdx_snake1.git** en una carpeta que se llame **examen_github2026**

---

## 3. Parte 1: Inicialización y primer commit en la rama principal

1. Inicializa el repositorio Git local en la carpeta del proyecto. Asegurate antes de borrar si lo hubiera el subdirectorio `.git`
2. Desde tu terminal, sitúate dentro de la carpeta de tu proyecto Java `core/src/main/java/com/politecnicomalaga/libgdxe1/`.
3. Asegúrate de estar trabajando en la rama principal y llamarla `main` en el caso de que no se llame así.
4. Prepara los archivos del proyecto y realiza tu **primer commit** sobre la rama principal con un mensaje descriptivo "Primer commit: base del proyecto Java"
5. Comprueba el historial (no el estado)

---

## 4. Parte 2: Trabajo en ramas y modificaciones en Java

Vas a crear **al menos dos ramas** a partir de la rama principal para realizar cambios independientes en tu código Java antes de integrarlos.

### Primera rama

1. Crea una rama nueva feature/mejora-java y cámbiate a ella:
2. Realiza una modificación en el fichero `Main.java`: añade un comentario java nuevo, detrás del que empieza por AAR con el texto: "mejorar la validación de datos de entrada y añadir comentarios Javadoc".
3. Comprueba los cambios, prepáralos y haz **al menos un commit** en esta rama con un mensaje "Cambio comentario realizado".

### Segunda rama

4. Vuelve a la rama principal y crea una **segunda rama** distinta:

```bash
git checkout -b feature/ajustes-java
```

5. Haz otra modificación en el proyecto. Crea un fichero MainDos.java con el contenido "public class MainDos {private int Id;}" y confírma los cambios en esta segunda rama.
6. Ejecuta la opción de git para visualizar el histórico más la situación actual para verificar que tus commits están repartidos entre ramas y no todo ha ocurrido en la rama principal.

---

## 5. Parte 3: Fusión (`merge`) sobre la rama principal

1. Cámbiate a tu **rama principal**:
2. Fusiona la **primera rama** sobre la rama principal.
3. Fusiona también la **segunda rama** sobre la rama principal
4. Comprueba que tu código Java en la rama principal incluye los cambios de ambas ramas.
5. Ejecuta el comando de git que muestra el historial y situación actual del repositorio.

---

## 6. Parte 4: Conexión con GitHub y subida (`push`)

1. Entra en tu cuenta personal de **GitHub** (con tu propio usuario) y crea un **nuevo repositorio** vacío (sin marcar *Add a README file*, ni `.gitignore` o licencia si ya tienes tu proyecto inicializado localmente, para evitar conflictos innecesarios al vincular).
   - Sugerencia de nombre: `ed-examen-git-java-iniciales` (por ejemplo, `ed-examen-git-java-jml`).
2. En tu terminal, dentro de la carpeta del proyecto Java, conecta el repositorio local con el remoto de GitHub:
3. Verifica que el remoto está bien conectado mediante el comando git adecuado.
4. Sube tu rama principal a GitHub:
5. Recarga la página del repositorio en GitHub y comprueba que:
   - Están tus archivos Java y el historial de commits.
   - Se reflejan las fusiones realizadas en la rama principal.

---

## 7. Cuestionario conceptual obligatorio (responde con tus propias palabras)

Al final del ejercicio, responde de forma clara y precisa a estas cuatro preguntas:

1. **¿Qué es un `commit`?** (Explica qué representa en Git y qué queda registrado cuando lo haces.)
2. **¿Qué es un `push`?** (Explica qué ocurre entre tu repositorio local y el repositorio remoto en GitHub al ejecutarlo.)
3. **¿Qué es un `pull`?** (Explica qué hace en el repositorio local y en qué situaciones de trabajo resulta necesario.)
4. **¿Qué es un conflicto al realizar `merge` de dos ramas?** (Explica por qué se produce y qué debes hacer para resolverlo.)

---

## 8. Entrega

Entrega en la tarea de la plataforma del centro un fichero PDF con:
- La **URL del repositorio** en tu cuenta de GitHub (con tu usuario personal).
- Capturas de la salida de terminal de los comandos usados en el examen.
- Tus respuestas escritas a las **4 preguntas del apartado 7**.

---

## 9. Rúbrica orientativa (10 puntos)

| Criterio | Puntos |
| --- | --- |
| Repositorio inicializado sobre el proyecto Java Snake1 y primer commit correcto en la rama principal | 1 |
| Creación de ramas, modificaciones reales en código Java y commits en cada rama | 3 |
| Fusión (`merge`) correcta de las ramas sobre la rama principal | 2,0 |
| Conexión con un nuevo repositorio en GitHub y subida correcta de tu repositorio | 2,0 |
| Respuestas correctas y comprensibles a las 4 preguntas conceptuales (0,5 pts c/u) | 2,0 |
