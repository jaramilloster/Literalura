# 📚 Literalura - Sistema de Búsqueda de Libros

Literalura es una aplicación de línea de comandos (CLI) desarrollada en **Java** con **Spring Boot** que permite buscar, gestionar y almacenar libros utilizando la API pública de **Gutendex**. Incluye funcionalidades avanzadas como filtros por idioma, autores vivos en un año específico y persistencia en base de datos **MySQL**.

---

## 🛠️ Tecnologías Utilizadas

- Java 17  
- Spring Boot 3.x  
- Spring Data JPA  
- MySQL (Base de datos)  
- Lombok (Simplificación de código)  
- Jackson (Procesamiento de JSON)  
- Maven (Gestión de dependencias)

---

## 🚀 Funcionalidades Principales

- 🔍 **Búsqueda de libros por título** (consulta en API Gutendex y base de datos local).  
- 📚 **Listado completo** de libros registrados.  
- 👤 **Búsqueda de autores** por nombre.  
- 🗓️ **Filtro de autores vivos** en un año específico.  
- 🌐 **Búsqueda de libros por idioma** (p. ej., `es` para español, `en` para inglés).  
- 💾 **Guardado de libros y autores** en base de datos.

---

## ⚙️ Configuración y Ejecución

### Requisitos Previos
- Java 17 JDK instalado.  
- MySQL Server en ejecución (configuración en `application.properties`).

### Pasos para Iniciar

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/Literalura.git
   cd Literalura
   ```

2. **Configurar la base de datos:**
   - Crear una base de datos llamada **`literalura1`** en MySQL.
   - Modificar credenciales en `src/main/resources/application.properties` si es necesario:
     ```properties
     spring.datasource.username=tu_usuario
     spring.datasource.password=tu_contraseña
     ```

3. **Ejecutar la aplicación:**
   ```bash
   ./mvnw spring-boot:run
   ```
   La aplicación iniciará y mostrará un menú interactivo en la terminal.

---

## 📸 Capturas de Pantalla

| Menú Principal | Búsqueda por Idioma |
| --- | --- |
| ![Menú Principal](https://read1.png) | ![Búsqueda por Idioma](https://read2.png) |

---

## 📊 Estructura del Proyecto

```text
Literalura/
├── src/
│   ├── main/java/com/desaliter/desafio/
│   │   ├── model/          # Entidades (Libro, Autor)
│   │   ├── repository/     # Repositorios JPA
│   │   ├── service/        # Lógica de negocio y consumo de API
│   │   ├── dto/            # Objetos de transferencia de datos
│   │   └── principal/      # Lógica de la interfaz CLI
│   └── resources/          # Configuración y banner
└── pom.xml                 # Configuración de Maven
```

---

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! Sigue estos pasos:

1. Haz un fork del proyecto.  
2. Crea una rama:
   ```bash
   git checkout -b feature/nueva-funcionalidad
   ```
3. Realiza tus cambios y haz commit:
   ```bash
   git commit -m "Añade X funcionalidad"
   ```
4. Haz push a la rama:
   ```bash
   git push origin feature/nueva-funcionalidad
   ```
5. Abre un Pull Request en GitHub.

---

## 📄 Licencia

Este proyecto está bajo la licencia **Apache 2.0**. Ver `LICENSE` para más detalles.

---

## 📝 Notas Adicionales

- Si encuentras algún problema, abre un *issue* en GitHub.  
- Proyecto desarrollado como parte del desafío de **Alura Latam** por **Luis Fernando Jaramillo**.

---

✨ ¡Disfruta explorando el mundo de los libros con Literalura! ✨
