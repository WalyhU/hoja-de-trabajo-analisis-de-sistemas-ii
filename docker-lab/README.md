# Hoja de Trabajo – Docker Compose: Flask + PostgreSQL

Aplicación de ejemplo que levanta una API Flask y una base de datos PostgreSQL usando Docker Compose. El servicio Flask expone endpoints para crear y listar mensajes almacenados en PostgreSQL con persistencia a través de un volumen.

## Requisitos
- Docker y Docker Compose v2.

## Cómo ejecutar
1. Construir y levantar los servicios:
   ```bash
   docker compose up --build -d
   ```
2. Verificar contenedores activos:
   ```bash
   docker ps
   ```
3. Probar la aplicación:
   ```bash
   curl http://localhost:8080
   curl -X POST "http://localhost:8080/add?texto=HolaDocker"
   curl http://localhost:8080/list
   ```
4. Comprobar persistencia:
   ```bash
   docker compose down
   docker compose up -d
   curl http://localhost:8080/list
   ```

## Capturas
![Docker Desktop mostrando contenedores](https://i.imgur.com/8kmcKbl.png)

![Salida de curl listando mensajes](https://i.imgur.com/MY6QU3A.png)

## Preguntas y respuestas
**1. ¿Por qué es mejor usar variables de entorno que hardcodear credenciales?**  
Porque evitan exponer secretos en el código o repositorios y permiten rotar credenciales o ajustar configuraciones por entorno sin reconstruir la imagen.

**2. ¿Qué ventaja ofrece Docker Compose frente a ejecutar contenedores por separado?**  
Compose declara toda la pila como código, de modo que un solo comando levanta, escala o detiene múltiples servicios coordinados, evitando errores manuales y facilitando compartir la configuración.

**3. ¿Qué sucede si eliminas el volumen `db_data`?**  
El próximo arranque crea un volumen vacío; la base de datos pierde las tablas y registros anteriores, por lo que los mensajes almacenados desaparecen.
