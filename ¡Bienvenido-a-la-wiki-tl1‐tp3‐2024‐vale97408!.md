# **``### RESPUESTAS- TRABAJO PRÁCTICO NRO 3``**

## _## ## ### 6) ¿Qué es una wiki?¿Para que suele usarse? Investigue, cómo usar la wiki del github. Cargue_
## _## ## ### en la wiki de su repositorio todas las respuestas._

### # Una wiki es un sitio web colaborativo que permite a los usuarios crear, editar y compartir contenido de forma sencilla. Su característica principal es que cualquier persona puede acceder y modificar el contenido de la wiki, lo que la convierte en una herramienta ideal para el trabajo en equipo y la creación de conocimiento colectivo.

### # Las wikis se basan en un sistema de páginas interconectadas mediante hipervínculos. Cada página puede contener texto, imágenes, videos, tablas y otros elementos multimedia. Además, las wikis suelen incluir herramientas de seguimiento de cambios, control de versiones y discusión para facilitar la colaboración entre usuarios.

### # **--- ¿Para qué suele usarse?**
### # Las wikis de GitHub son una herramienta versátil que puede usarse para diversos propósitos dentro de la plataforma, algunos usos son: 

### * # Documentación de proyectos:Crear documentación detallada y actualizada sobre proyectos de software, hardware o de cualquier otro índole. Permiten organizar la información de manera clara y accesible para todos los colaboradores, facilitando la comprensión del proyecto y su funcionamiento.

### * # -Sitios web de conocimiento:Sirven como base para crear sitios web de conocimiento en los que se reúne información relevante sobre un tema específico. Esta información puede ser compartida y enriquecida por la comunidad de usuarios, fomentando el aprendizaje colaborativo y la creación de un recurso valioso para todos.

### * # -Gestión de proyectos:De manera eficiente, centraliza la información y las tareas en un único lugar. Permiten asignar responsabilidades, realizar un seguimiento del progreso, mantener la comunicación fluida entre los miembros del equipo y registrar decisiones importantes.

### * # -Aprendizaje colaborativo: Crear entornos de aprendizaje colaborativo para los estudiantes que permten pueden facilitar el intercambio de ideas, la construcción del conocimiento y el desarrollo de habilidades de trabajo en equipo.

### * # -Comunidades en línea:Punto de encuentro para quienes comparten intereses comunes. Permiten a los miembros de la comunidad interactuar, compartir información, organizar eventos y construir relaciones duraderas.



### **# ---¿Cómo usar la wiki de GitHub?**
### # GitHub ofrece una wiki integrada para cada repositorio. Para utilizarla, solo tienes que seguir estos pasos:

### # Accede a tu repositorio en GitHub.
### # Haz clic en la pestaña "Wiki".
### # Si la wiki no existe, haz clic en "Crear wiki".
### # Comienza a crear y editar páginas en tu wiki.



## ### _## 7) En la Wiki de su repositorio: explique con sus propias palabras cuál es la diferencia entre_
## ### _## memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos_
## ### _## se debe usar cada una?_

### # **---Diferencia  entre Memoria Dinámica y Memoria Estática**

###  # La diferencia entre memoria estática y dinámica radica en el momento y la forma en que se asigna y libera la memoria, también por sus características y aplicaciones específicas. Su elección depende de las necesidades específicas del programa y del diseño de datos que se requiera para la implementación.



### **# -----Memoria Estática**
### # La memoria estática se caracteriza por su asignación fija durante la compilación del programa. Esto significa que el tamaño y la ubicación de la memoria estática se definen en el código fuente y no cambian durante la ejecución del programa, permaneciendo en memoria durante toda la ejecución del programa.

### # **---Características principales**

### * -Asignación fija: El tamaño y la ubicación se definen en tiempo de compilación.
### * -Gestión automática: El compilador se encarga de la asignación y desasignación de memoria.
### * -Acceso rápido: La memoria estática suele estar ubicada en la memoria caché del procesador, lo que permite un acceso rápido.
### * -Vida útil: La memoria estática existe durante toda la ejecución del programa.
### * -La memoria estática se asigna antes de que comience la ejecución del programa.

### # **---¿Cuándo usar memoria estática?**
### # Se utiliza cuando el tamaño y el tiempo de vida de las variables son conocidos y constantes durante la ejecución del programa.Generalmente para variables globales, variables locales estáticas dentro de funciones y constantes.



### **# -----Memoria Dinámica:**
### # La memoria dinámica se refiere a la asignación de memoria durante la ejecución del programa. En este caso, la cantidad de memoria necesaria y la vida útil de las variables pueden determinarse y cambiarse durante la ejecución del programa. Se asigna y libera explícitamente por el programador según sea necesario y su tamaño y su ubicación  se gestionan mediante mecanismos dinámicos, como el uso de punteros.

### # ---Características de la memoria dinámica

### * # -Se asigna y libera en tiempo de ejecución utilizando funciones como malloc, calloc, realloc y free.
### * # -La cantidad de memoria asignada puede variar según las necesidades del programa.
### * # -Requiere una gestión cuidadosa para evitar problemas como fugas de memoria y fragmentación.
### * # -Asignación flexible: El tamaño y la ubicación se asignan durante la ejecución del programa.
### * # -Gestión manual: El programador es responsable de la asignación y desasignación de memoria mediante punteros.
### * # -Acceso variable: El acceso a la memoria dinámica puede ser más lento que a la memoria estática debido a su ubicación variable.
### * # -Vida útil: La memoria dinámica existe solo durante el tiempo que la necesita el programa.



### **# ---¿Cuándo usar memoria dinámica?**
### # Se utiliza cuando no se conoce el tamaño exacto de los datos en tiempo de compilación, cuando el tamaño de los datos puede cambiar durante la ejecución o cuando se necesita memoria temporal para cálculos o funciones específicas.
### # Es útil para estructuras de datos dinámicas como listas enlazadas, pilas, colas y árboles.
### # Se usa para asignar memoria solo cuando es necesario para optimizar el uso de recursos, es decir, gestionar eficientemente la memoria ajustando el tamaño de las asignaciones según las necesidades del programa.
