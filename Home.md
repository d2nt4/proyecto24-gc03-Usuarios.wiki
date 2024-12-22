# Informe sobre 🌩️ `SonarCloud`

## 📄 Introducción
Bienvenido a la sección de documentación de errores del proyecto `proyecto-gc03-Usuarios`.  
Esta wiki tiene como objetivo registrar los errores encontrados durante el desarrollo, sus causas, y las soluciones implementadas.  
El propósito es facilitar el mantenimiento, optimizar la calidad del código y proporcionar una referencia para futuros desarrolladores que trabajen en el repositorio.  

## 📊 Contexto
El proyecto proyecto-gc03-Usuarios es un microservicio desarrollado en Spring-Boot que forma parte de la aplicación `StreamHub`. Se hizo un fork de este repositorio desde la organización de `UExGPSASEE` para no interferir con el proyecto en producción.
Se ha utilizado `SonarCloud` para analizar el código, detectar errores y vulnerabilidades en este microservicio de `Usuarios`.

## ☁️ SonarCloud (SonarQube)
Enlace a SonarCloud: https://sonarcloud.io/project/overview?id=d2nt4_proyecto24-gc03-Usuarios

### 🔌 Conexión
Se configuró SonarCloud para habilitar el análisis de calidad de código en el proyecto.

Las acciones realizadas fueron:

* Se asignó la cuenta de Github como una organización a SonarCloud.
* Se creó un proyecto en la plataforma SonarCloud vinculado al repositorio fork.

### 🐈‍⬛ GitHub Actions
Para automatizar el análisis del código, se añadió una GitHub Action al repositorio:

* Se configuró de un flujo de trabajo en el archivo `.github/workflows/build.yml` para ejecutar SonarCloud en cada push y pull request.
* Se incluyeron credenciales de acceso seguras mediante `GitHub Secrets` para autorizar la integración con SonarCloud.

---

## ❌ Resolución de Errores

### 🚨 Criticidad Alta   

#### 🔍 Error 1: Define a constant instead of duplicating this literal "Usuario no encontrado con el correo: " 3 times en src/main/java/org/openapitools/service/CustomUserDetailsService.java
- **Tipo:** Mantenibilidad.
- **Descripción:** Problema de duplicidad de código en los mensajes de error.  
- **Causa:** String literals duplicados.
- **Solución:** Definición de una constante con un mensaje para utilizar múltiples veces en el código.
- **Enlace a la indicencia:** https://sonarcloud.io/project/issues?open=AZOREmXDKU9qzJkc3e8N&id=d2nt4_proyecto24-gc03-Usuarios

#### 🔍 Error 2: Refactor this method to not always return the same value en src/main/java/org/openapitools/service/CustomUserDetailsService.java
- **Tipo:** Mantenibilidad.
- **Descripción:** Problema de retorno del mismo valor en un método. 
- **Causa:** Los retornos en el método no son variantes.
- **Solución:** Método refactorizado para devolver un sólo valor.
- **Enlace a la incidencia:** https://sonarcloud.io/project/issues?open=AZORGaQZ-QyErsfDoTmz&id=d2nt4_proyecto24-gc03-Usuarios

### 🚦 Criticidad Media

#### 🔍 Error 3: Define and throw a dedicated exception instead of using a generic one en src/main/java/org/openapitools/controller/AuthController.java
- **Tipo:** Mantenibilidad.
- **Descripción:** Uso de excepciones genéricas en lugar de unas más específicas.
- **Causa:** Excepciones genéricas que no dan detalles específicos en los errores. 
- **Solución:** Uso de excepciones adecuadas.
- **Enlace a la incidencia:** https://sonarcloud.io/project/issues?open=AZOREmW4KU9qzJkc3e8G&id=d2nt4_proyecto24-gc03-Usuarios

### ⚠️ Criticidad Baja

#### 🔍 Error 4: Remove this unused import 'org.springframework.web.bind.annotation.PostMapping' en src/main/java/org/openapitools/controller/AdminApiController.java
- **Tipo:** Mantenibilidad.
- **Descripción:** Imports incluidos que no se usan.
- **Causa:** Dependencias incluidas sin utilización en el código.
- **Solución:** Eliminar las dependencias que no tienen uso.
- **Enlace a la incidencia:** https://sonarcloud.io/project/issues?open=AZOREmWuKU9qzJkc3e8E&id=d2nt4_proyecto24-gc03-Usuarios

## ✅ Validación tras corrección
Se ejecutaron los `merge` correspondientes hacia la rama main. Esto activó automáticamente el análisis de SonarCloud a través de las GitHub Action configuradas, confirmando que las correcciones eliminaron los fallos reportados inicialmente.

## 💭 Conclusiones finales
A lo largo del análisis se ha mejorado la calidad del código mediante la corrección de errores críticos, de media y baja criticidad, con un enfoque en aumentar reducir duplicidades y fortalecer la seguridad del proyecto. Las revisiones constantes han permitido alcanzar una mayor mantenibilidad y fiabilidad, aunque persisten desafíos como incrementar la cobertura en áreas clave y seguir revisando `code smells` de menor prioridad.

## ©️ Autor
[@d2nt4](https://github.com/d2nt4) (dtorrescb@alumnos.unex.es)
