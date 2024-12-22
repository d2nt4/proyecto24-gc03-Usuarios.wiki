# Documentación de Errores y Soluciones del Proyecto

## 📄 Introducción
Bienvenido a la sección de documentación de errores del proyecto **[Nombre del Proyecto]**.  
Esta wiki tiene como objetivo registrar los errores encontrados durante el desarrollo, sus causas, y las soluciones implementadas.  
El propósito es facilitar el mantenimiento, optimizar la calidad del código y proporcionar una referencia para futuros desarrolladores que trabajen en el repositorio.  

## 📊 Contexto
El proyecto [Nombre del Proyecto] es una aplicación [breve descripción del proyecto, por ejemplo: API REST desarrollada con Spring Boot que gestiona usuarios y pedidos].  
Durante el desarrollo y la integración continua, se utiliza **SonarCloud** para analizar el código, detectar errores, vulnerabilidades, y "code smells".  

Esta documentación se actualiza periódicamente a medida que se corrigen los errores detectados por SonarCloud u otras herramientas de análisis estático.  

## 🗂️ Estructura de la Documentación
- [Errores Críticos](#errores-críticos)  
- [Vulnerabilidades de Seguridad](#vulnerabilidades-de-seguridad)  
- [Code Smells](#code-smells)  
- [Errores Menores](#errores-menores)  
- [Duplicación de Código](#duplicación-de-código)  
- [Cobertura de Pruebas](#cobertura-de-pruebas)  

---

## 🚨 Errores Críticos  
**Descripción General:**  
Errores que pueden afectar gravemente la funcionalidad de la aplicación o causar fallos en tiempo de ejecución.  

### 🔍 Error 1: Null Pointer Exception en [Nombre de la Clase/Archivo]  
- **Fecha de Detección:** 2024-12-22  
- **Descripción:** Se lanza una excepción `NullPointerException` cuando la variable `user` es `null` en el método `getUserDetails()`.  
- **Causa:** Falta de validación previa al acceso de un objeto.  
- **Solución Implementada:**  
```java
if(user != null) {
    return user.getDetails();
} else {
    throw new UserNotFoundException("El usuario no existe.");
}