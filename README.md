En este proyecto desarrollé una aplicación de escritorio en Python utilizando PySide6, con la finalidad de registrar la información básica de una persona a través de una interfaz gráfica. 
Desde el inicio, el enfoque del proyecto fue organizar correctamente el código y separar responsabilidades, evitando que toda la lógica esté en un solo archivo. Por esta razón, el proyecto se encuentra dividido en capas como Dominio, Servicio y la interfaz gráfica.
La aplicación permite ingresar datos como el nombre, apellido, número de cédula, sexo y correo electrónico de una persona. Antes de guardar la información, el sistema verifica que los datos ingresados sean correctos. Si algún campo está vacío o contiene información inválida, se muestra un mensaje de advertencia para que el usuario pueda corregirlo.
Cuando todos los datos son válidos, se crea un objeto de tipo Persona y se muestra un mensaje confirmando que la información fue guardada correctamente. También se incluye la opción de limpiar el formulario para ingresar nuevos datos.

<img width="1365" height="767" alt="Captura de pantalla 2026-01-27 220525" src="https://github.com/user-attachments/assets/23d2eeec-60a8-4455-a021-9c63e27b7688" />

<img width="1366" height="768" alt="Captura de pantalla 2026-01-27 220620" src="https://github.com/user-attachments/assets/f63aab60-8e1f-49c0-b8a8-dedac52f6f3c" />

<img width="1366" height="768" alt="Captura de pantalla 2026-01-27 220634" src="https://github.com/user-attachments/assets/534823a2-bcf4-4839-b0b1-97da788d58f1" />

Interfaz Gráfica

<img width="1366" height="768" alt="Captura de pantalla 2026-01-27 220852" src="https://github.com/user-attachments/assets/2baeff87-096b-47cc-a6f5-76f902a7c526" />
