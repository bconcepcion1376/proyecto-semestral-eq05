# Respaldo y restauración de la base de datos

## Requisitos
New-Item -ItemType Directory -Force C:\respaldos
XAMPP con MySQL encendido.
Se usa el usuario root porque es una tarea de administración. El usuario bcc de la aplicación solo tiene SELECT, INSERT, UPDATE, DELETE y EXECUTE, y no le alcanza para exportar.
Los respaldos se guardan en C:\respaldos, fuera del repositorio, porque tienen datos personales y hashes de contraseñas.

## 1. Respaldo
C:\xampp\mysql\bin\mysqldump.exe -u root --routines --triggers --default-character-set=utf8mb4 --result-file=C:\respaldos\mediaagenda_2026-12-02.sql mediaagenda

--mysqldump: genera un archivo .sql con la estructura y los datos.
--routines --triggers: también guarda los procedimientos almacenados.
--default-character-set=utf8mb4: conserva tildes, ñ y apóstrofos (ej. Núñez-O'Hara).
--result-file: escribe el archivo directamente. En PowerShell no se usa > porque guarda en otra codificación.

## 2. Restauración
C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE mediaagenda_restaurada CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci"--result-file=C:\respaldos\mediaagenda_2026-12-02.sql mediaagenda

Se restaura en una base aparte para probar sin arriesgar la base real.
source ejecuta dentro de MySQL todas las instrucciones del archivo.
En la captura aparece el error 1007 porque la base de prueba ya existía de un intento anterior. Estaba vacía, así que se usó igual.

C:\xampp\mysql\bin\mysql.exe -u root --default-character-set=utf8mb4 mediaagenda_restaurada -e "source C:/respaldos/mediaagenda_2026-12-02.sql"

## 3. Verificación
C:\xampp\mysql\bin\mysql.exe -u root --default-character-set=utf8mb4 -e "SELECT COUNT(*) AS citas FROM mediaagenda_restaurada.citas; SELECT COUNT(*) AS pacientes FROM mediaagenda_restaurada.paciente;"

## Evidencia
![Restauración exitosa](validacion/restauracion.png)