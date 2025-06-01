# Wiki: Instalación y uso básico de MongoDB

## ¿Qué es MongoDB?

MongoDB es una base de datos NoSQL orientada a documentos. Permite almacenar información en un formato tipo JSON (internamente BSON), lo que la hace flexible, escalable y fácil de usar para aplicaciones modernas.

---

## Instalación de MongoDB en Windows

### Requisitos previos

- Windows 10 o superior (64 bits)
- Acceso de administrador

### Paso 1: Descargar MongoDB

1. Visita: [https://www.mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
2. Elige:
   - **Versión**: la más reciente estable
   - **Plataforma**: Windows
   - **Paquete**: MSI

### Paso 2: Instalar MongoDB

1. Ejecuta el instalador `.msi`
2. Acepta los términos de uso
3. Selecciona el tipo de instalación **Complete**
4. Marca la opción **Install MongoDB as a Service**
5. (Opcional) Instala MongoDB Compass para usar una interfaz gráfica

### Paso 3: Configurar variables de entorno

1. Ve a: `Panel de control > Sistema > Configuración avanzada del sistema > Variables de entorno`
2. Agrega al `Path` del sistema esta ruta:
