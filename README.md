# Gestor de Prendas – Proyecto en Java

Este proyecto es una aplicación de consola hecha en Java que permite gestionar un pequeño inventario de prendas.  
Además, se implementó un sistema básico de inicio de sesión para acceder al menú principal.

---

## ✔ Cambios y correcciones realizadas

Durante la revisión del código original se encontraron varios errores y partes incompletas.  
Estos fueron los ajustes principales:

### 🔧 Correcciones
- Se agregaron las importaciones necesarias para evitar errores de compilación.
- Se corrigieron variables que estaban mal declaradas o que nunca habían sido creadas.
- Se organizó el menú para que aparezca en el orden correcto y funcione sin saltos.
- Se arregló la condición del ciclo `do-while`, que antes impedía que el programa terminara.
- Se reemplazó el inventario “de prueba” por uno dinámico usando un `ArrayList`.
- Se ajustó el manejo de excepciones para evitar cierres inesperados cuando el usuario digita valores inválidos.

---

## 🆕 Funcionalidades agregadas

### 🔐 Sistema de Login
Antes de acceder a la aplicación, el usuario debe ingresar:

- Nombre de usuario  
- Correo  
- Contraseña  

(En esta versión solo se solicita la información; más adelante se puede implementar una validación completa.)

### 📦 Gestión de Inventario
Una vez dentro del sistema, el usuario puede:

1. **Guardar una prenda**, ingresando:
   - Nombre  
   - Talla  
   - Precio  
2. **Ver el inventario** con todas las prendas registradas.  
3. **Salir del programa**.

El inventario se maneja usando un `ArrayList`, lo que permite almacenar varias prendas de forma dinámica.

---

## ▶ Cómo usar el programa

1. Ejecutar la clase `Main`.
2. Ingresar los datos del login.
3. Seleccionar una opción del menú.
4. Seguir las instrucciones que se muestran en pantalla.



