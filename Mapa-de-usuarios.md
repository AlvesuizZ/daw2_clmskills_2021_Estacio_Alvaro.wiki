# Mapa de Usuarios

## Historias de Usuario

---

## Zona Pública  

### 01 - Explorar el catálogo de animales  
**Como visitante, quiero ver los animales organizados por categorías, para encontrar información fácilmente.**  

#### Criterios de Aceptación:
- El usuario puede hacer clic en una categoría y ver los animales disponibles.  
- Los datos de los animales se cargan dinámicamente.  
- La paginación permite navegar entre los animales de cada categoría.  

---

### 02 - Ver detalles de un animal  
**Como visitante, quiero hacer clic en un animal y ver su información detallada, para conocer más sobre él.**  

#### Criterios de Aceptación:
- Al hacer clic en la imagen de un animal, se muestra una tarjeta con su información.  
- La tarjeta incluye taxonomía y descripciones adicionales.  

---

### 03 - Contactar con los administradores  
**Como visitante, quiero enviar un mensaje a los administradores desde el formulario de contacto, para realizar consultas.**  

#### Criterios de Aceptación:
- El formulario tiene validaciones de campos obligatorios y formato de correo.  
- El mensaje se guarda en la base de datos y se confirma el envío.  

---

### 04 - Aceptar términos y cookies  
**Como visitante, quiero aceptar o rechazar las cookies, para controlar mi privacidad.**  

#### Criterios de Aceptación:
- Se muestra un modal con los términos de uso.  
- La selección se almacena y no vuelve a mostrarse hasta cambiar de preferencia.  

---

## Zona Privada  

### 05 - Registrarse en la plataforma  
**Como usuario, quiero registrarme en la plataforma con mis datos, para gestionar contenido.**  

#### Criterios de Aceptación:
- Se validan los datos del formulario con Bootstrap Validator.  
- Se verifica la disponibilidad del nombre y correo en tiempo real.  
- Se muestra un mensaje de éxito o error sin recargar la página.  

---

### 06 - Iniciar sesión  
**Como usuario, quiero ingresar a mi cuenta con email y contraseña, para acceder a las funciones privadas.**  

#### Criterios de Aceptación:
- Se validan credenciales y se inicia sesión con una cookie.  
- Si hay un error, se muestra un mensaje en rojo sin recargar la página.  

---

### 07 - Agregar un nuevo animal  
**Como usuario, quiero añadir animales con su información completa, para compartirlos en la plataforma.**  

#### Criterios de Aceptación:
- Se valida que el nombre y el nombre científico sean únicos.  
- Se sube una imagen con un límite de tamaño y formato.  
- Se incluyen detalles de taxonomía y descripciones adicionales.  
- Se muestra un mensaje de éxito tras la inserción.  

---

### 08 - Modificar un animal  
**Como usuario, quiero editar la información de un animal, para corregir o actualizar datos.**  

#### Criterios de Aceptación:
- Se muestra un formulario con los datos actuales.  
- Se validan los campos antes de guardar cambios.  
- Se muestra una confirmación tras la actualización.  

---

### 09 - Eliminar un animal  
**Como usuario, quiero borrar un animal, para retirar información obsoleta.**  

#### Criterios de Aceptación:
- Se solicita confirmación antes de eliminar.  
- Se muestra un mensaje tras la eliminación.  

---

### 10 - Gestionar categorías (Admin)  
**Como administrador, quiero agregar, editar y eliminar categorías, para mantener organizado el catálogo.**  

#### Criterios de Aceptación:
- Se validan nombres únicos para categorías.  
- Se sube una imagen representativa.  
- Al eliminar una categoría, se eliminan los animales asociados.  

---