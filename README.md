#PORTAFOLIO DESARROLLO DE APLICACIONES MOVILES. 

NOMBRE: Alexis Leopoldo Valdivia Peralta.

- **Número de lista:** 22
- **Grupo:** ITIID4
- **Materia:** Dessarrollo de Aplicaciones Móviles

# TABLA DE CONTENIDO DEL REPOSITORIO

| Archivo               | El Codigo hace:                                                                                                            |   |    |
| --------------------- | --------------------------------------------------------------------------------------------------------------------- | - | -- |
| 01_holaMundo.dart     | Imprime un mensaje básico en consola (“Hola Mundo”). Sirve para entender la estructura mínima de un programa en Dart. |   |    |
| 02_DataTypes.dart     | Muestra los tipos de datos básicos en Dart como `int`, `double`, `String`, `bool` y cómo se declaran variables.       |   |    |
| 03_finalConst.dart    | Explica la diferencia entre `final` y `const` para declarar constantes en Dart.                                       |   |    |
| 04_comments.dart      | Enseña cómo usar comentarios de una línea (`//`) y múltiples líneas (`/* */`).                                        |   |    |
| 05_mathOperators.dart | Demuestra el uso de operadores matemáticos como suma, resta, multiplicación y división.                               |   |    |
| 06_operators.dart     | Presenta operadores lógicos y relacionales como `==`, `!=`, `>`, `<`, `&&`, `                                         |   | `. |
| 07_read.dart          | Permite leer datos desde la consola usando `stdin`. Introduce entrada de datos por el usuario.                        |   |    |
| 08_helloName.dart     | Solicita el nombre del usuario y muestra un saludo personalizado.                                                     |   |    |
| 09_sum.dart           | Pide números al usuario y realiza una suma. Practica entrada y conversión de datos.                                   |   |    |
| 10_concat.dart        | Une cadenas de texto (concatenación) usando operadores o interpolación de strings.                                    |   |    |
| 11_mayor.dart         | Compara números para determinar cuál es mayor usando estructuras `if`.                                                |   |    |
| 12_nestedIF.dart      | Utiliza estructuras condicionales anidadas (`if` dentro de `if`).                                                     |   |    |
| 13_area.dart          | Calcula el área de una figura (probablemente triángulo, cuadrado o círculo) usando fórmulas matemáticas.              |   |    |
| 14_tablas.dart        | Genera tablas de multiplicar usando ciclos (`for` o `while`).                                                         |   |    |
| 15_grades.dart        | Evalúa calificaciones y determina resultados (aprobado/reprobado) mediante condicionales.                             |   |    |
| 16_suma.dart          | Realiza suma usando ciclos (posiblemente suma acumulativa).                                                           |   |    |
| 17_labes.dart         | Muestra el uso de etiquetas (`labels`) en ciclos para controlar el flujo del programa.                                |   |    |
| 18a_functions.dart    | Introduce funciones básicas en Dart (declaración y llamada).                                                          |   |    |
| 18b_functions.dart    | Amplía el uso de funciones, posiblemente con parámetros y valores de retorno.                                         |   |    |
| 19_cousins.dart       | Determina si un número es primo (probablemente usando ciclos y condicionales).                                        |   |    |
| 20a_factorial.dart    | Calcula el factorial de un número usando ciclos.                                                                      |   |    |
| 20b_factorial.dart    | Calcula el factorial usando funciones o recursividad.                                                                 |   |    |
| README.md             | Archivo descriptivo del proyecto que explica el contenido del portafolio.                                             |   |    |



# INVESTIGACIÓN

##FUNCIONAMIENTO DE LAS RAMAS EN GIT

El funcionamiento de las ramas en Git es uno de los conceptos más importantes para el desarrollo de software moderno, porque permite trabajar en diferentes versiones de un proyecto sin afectar el código principal.

### RAMA EN GIT

Una rama (branch) es una línea independiente de desarrollo dentro de un repositorio.

Cuando creas un proyecto en Git, por defecto se genera una rama principal llamada:

- main (antes llamada master)

Esta rama suele contener la versión estable del proyecto.

### FUNCIONAMIENTO LAS RAMAS

Internamente, Git no copia todo el proyecto cuando creas una rama.
Lo que hace es crear un apuntador (pointer) a un commit específico.

Cada vez que haces un commit:

- Git guarda una instantánea del proyecto.
- La rama simplemente se mueve para apuntar al nuevo commit.

Esto hace que las ramas sean:

- Muy ligeras
- Rápidas de crear
- Fáciles de eliminar

### LAS RAMAS

Las ramas permiten:

- Desarrollar nuevas funciones sin afectar el código estable
- Corregir errores sin interrumpir el trabajo principal
- Trabajar en equipo sin conflictos constantes
- Probar ideas experimentales

Ejemplo típico de flujo de trabajo:

- main → versión estable
- feature/login → nueva funcionalidad
- bugfix/error-formulario → corrección de error

### COMANDOS BÁSICOS PARA MANEJAR RAMAS
*Ver ramas existentes*
git branch

*Crear una nueva rama*
git branch nombre-rama

*Cambiar de rama*
git checkout nombre-rama

*O con el comando moderno:*
git switch nombre-rama

*Crear y cambiar a la vez*
git checkout -b nombre-rama

*O:*
git switch -c nombre-rama

### MERGE

*Cuando terminas de trabajar en una rama, puedes unirla a otra usando:*

git merge nombre-rama

Esto combina los cambios de una rama en otra (generalmente hacia main).

Si dos ramas modificaron la misma línea de código, ocurre un conflicto, y debes resolverlo manualmente.

.

### EJEMPLO PRÁCTICO SENCILLO

- Estás en main
- Creas una rama llamada feature-menu
- Trabajas y haces commits
- Regresas a main
- Haces git merge feature-menu
- Los cambios se integran al proyecto principal

### FLUJO DE TRABAJO MÁS COMÚN

Un modelo muy usado es:

- Rama main → producción
- Rama develop → integración
- Ramas feature/*
- Ramas hotfix/*

Este modelo es conocido como Git Flow.

### VENTAJAS DE USAR RAMAS

- Seguridad (no rompes producción)
- Organización
- Trabajo paralelo
- Mejor control de versiones
- Facilita colaboración en equipos grandes

# COMANDOS PARA MOVERSE ENTRE DIRECTORIOS

### Ver en qué carpeta estás
Get-Location

*Alias:*

pwd

*Muestra la ruta actual donde te encuentras.*

### Ver el contenido de una carpeta
Get-ChildItem

*Alias:*

ls

*Lista archivos y carpetas del directorio actual.*

### Cambiar de directorio
Set-Location nombre_carpeta

*Alias más común:*

cd nombre_carpeta

*Te mueve a la carpeta indicada.*
*Ejemplo:*

cd Documentos

### Subir un nivel (regresar a la carpeta anterior)
cd ..

*Los dos puntos (..) significan “carpeta padre”.*

### Subir varios niveles
cd ..\..

*Cada .. sube un nivel.*

### Ir a una ruta específica (ruta absoluta)
cd C:\Users\Alexis\Desktop

*Te lleva directamente a esa ubicación sin importar dónde estés.
*

### Ir al directorio raíz
cd \

*Te mueve al inicio del disco (por ejemplo C:\).*

### Cambiar entre discos

*Si estás en C: y quieres ir a D:*

D:

*O también:*

cd D:\

### TABLA DE COMANDOS

| Acción               | Comando      |
| -------------------- | ------------ |
| Ver ubicación actual | `pwd`        |
| Ver archivos         | `ls`         |
| Entrar a carpeta     | `cd nombre`  |
| Subir nivel          | `cd ..`      |
| Ir a ruta completa   | `cd C:\ruta` |
| Cambiar de disco     | `D:`         |

# MANEJO DE ARCHIVOS EN POWERSHELL

El manejo de archivos en PowerShell permite crear, copiar, mover, renombrar y eliminar archivos de manera rápida mediante comandos (cmdlets).

### Crear archivos
*Crear un archivo vacío*
New-Item archivo.txt

*Alias:*

ni archivo.txt

*También puedes especificar tipo:*

New-Item -Path archivo.txt -ItemType File

### Escribir contenido en un archivo
*Crear archivo y agregar texto*
Set-Content archivo.txt "Hola mundo"

*Agregar texto sin borrar lo anterior*
Add-Content archivo.txt "Nueva línea"

### Ver contenido de un archivo
Get-Content archivo.txt

*Alias:*

cat archivo.txt

### Copiar archivos
Copy-Item archivo.txt C:\Respaldo\

*Alias:*

cp archivo.txt C:\Respaldo\

### Mover archivos
Move-Item archivo.txt C:\Documentos\

*Alias:*

mv archivo.txt C:\Documentos\

### Renombrar archivos
Rename-Item archivo.txt nuevoNombre.txt

*Alias:*

ren archivo.txt nuevoNombre.txt

###Eliminar archivos
Remove-Item archivo.txt

*Alias:*

del archivo.txt

### Para forzar eliminación:

Remove-Item archivo.txt -Force

### Ver propiedades de un archivo
Get-Item archivo.txt


# MARKDOWN

Markdown es un lenguaje de marcado ligero creado por John Gruber en 2004.
Su objetivo fue permitir escribir documentos con formato sin usar etiquetas complejas como en HTML.

Se usa mucho para:

- Documentación técnica
- Archivos README.md
- Blogs
- Apuntes
- Documentación en GitHub

A diferencia de HTML:

- Markdown es más simple
- Es más legible en texto plano
- Se convierte fácilmente a HTML

Muchísimas plataformas lo utilizan, especialmente GitHub para documentar proyectos.

### FUNCIONAMIENTO MARKDOWN

*Sintaxis básica de Markdown*
*Encabezados*
# Título grande
## Subtítulo
### Sección
#### Sub-sección

*Texto en negrita y cursiva*
**Negrita**
*Cursiva*
***Negrita y cursiva***

*Listas*
Lista con viñetas
- Elemento 1
- Elemento 2
  - Sub elemento

Lista numerada
1. Primero
2. Segundo
3. Tercero

*Enlaces*
[Google](https://www.google.com)

*Imágenes*
![Texto alternativo](imagen.jpg)

*Código*
Código en línea
`console.log("Hola")`

*Bloque de código*
<pre> ```javascript function saludar() { console.log("Hola mundo"); } ``` </pre>

*Citas*
> Esto es una cita

*Tablas más técnicas*

| Comando | Descripción | Ejemplo |
|---------|------------|---------|
| cd      | Cambiar directorio | cd Documentos |
| ls      | Listar archivos | ls -la |
| mkdir   | Crear carpeta | mkdir proyecto |

*Línea divisoria*

---

### Markdown vs HTML

| Característica | Markdown      | HTML       |
| -------------- | ------------- | ---------- |
| Dificultad     | Baja          | Media      |
| Legibilidad    | Alta          | Media      |
| Control visual | Limitado      | Completo   |
| Uso común      | Documentación | Sitios web |

### Versiones y extensiones

Markdown tiene variaciones llamadas flavors, por ejemplo:

- GitHub Flavored Markdown (GFM)
- Markdown Extra
- CommonMark

Estas agregan funciones como:

- Tablas
- Checklists
- Código con resaltado

# NETFLIX Y SUS ARQUITECTURAS

La empresa Netflix no utiliza una sola arquitectura de software, sino una combinación de varias. Esto se debe a la magnitud y complejidad de su plataforma. Netflix no solo transmite video; también gestiona recomendaciones personalizadas, autenticación de usuarios, facturación, análisis de datos en tiempo real y distribución global de contenido. Cada uno de estos componentes tiene necesidades técnicas distintas, por lo que aplicar un único modelo arquitectónico sería ineficiente.

En lugar de eso, Netflix implementa una arquitectura híbrida, es decir, una combinación de distintos estilos arquitectónicos que trabajan de forma integrada. Entre los principales enfoques que utiliza se encuentran:

- Arquitectura de microservicios
- Arquitectura basada en eventos
- Sistemas distribuidos
- Infraestructura en la nube

Los microservicios permiten dividir el sistema en pequeñas aplicaciones independientes que pueden desarrollarse, desplegarse y escalarse por separado. Por ejemplo, el sistema de recomendaciones puede funcionar de manera independiente al sistema de reproducción de video. Esto mejora la escalabilidad y la tolerancia a fallos.

Por otra parte, la arquitectura basada en eventos permite que los servicios se comuniquen mediante notificaciones o eventos sin depender directamente uno del otro. Esto facilita el procesamiento masivo de datos, como métricas de visualización o comportamiento del usuario. La combinación de estos modelos no es una excepción, sino una práctica común en sistemas empresariales de gran escala.

En general, sí es posible combinar diferentes tipos de arquitectura, y de hecho es recomendable cuando el sistema lo requiere. Existen varias formas de hacerlo:

- Por dominios: cada área del sistema utiliza la arquitectura que mejor se adapta a sus necesidades.
- Por evolución: un sistema puede iniciar como monolito y transformarse gradualmente en microservicios.
- Por capas: distintas capas (presentación, lógica de negocio y datos) pueden usar enfoques arquitectónicos distintos.

Este enfoque se conoce como arquitectura evolutiva, ya que el sistema se adapta conforme crece y cambian sus requerimientos.

# NUMERO OPTIMO DE COLABORADORES EN UN PROYECTO

El número óptimo de desarrolladores en un proyecto, no existe una cifra universal. El tamaño ideal del equipo depende de factores como la complejidad del sistema, el presupuesto disponible, el tiempo de entrega y el tipo de arquitectura implementada. Sin embargo, en ingeniería de software se ha demostrado que equipos demasiado grandes pueden reducir la eficiencia debido al aumento en la comunicación y coordinación.

El ingeniero Fred Brooks explicó este fenómeno en su libro The Mythical Man-Month, donde establece que agregar más personas a un proyecto retrasado puede retrasarlo aún más. Esto se debe a que cada nuevo integrante incrementa exponencialmente las líneas de comunicación dentro del equipo.

En la práctica, muchas empresas tecnológicas, como Amazon, promueven equipos pequeños y autónomos. Su filosofía del “Two Pizza Team” sugiere que un equipo ideal debe estar compuesto por aproximadamente 6 a 8 personas, lo suficiente para mantener agilidad, comunicación clara y responsabilidad compartida.


# TABLA DE CONTENIDO

[TOCM]

[TOC]

