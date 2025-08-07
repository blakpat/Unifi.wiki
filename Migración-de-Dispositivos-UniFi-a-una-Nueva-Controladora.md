Este documento describe el proceso paso a paso para migrar dispositivos UniFi desde una controladora antigua a una nueva, manteniendo su configuración y conectividad.

## Índice

| Paso | Descripción |
|------|-------------|
| [1](#1-realizar-backup-de-la-controladora-antigua) | Realizar backup de la controladora antigua |
| [2](#2-restaurar-el-backup-en-la-nueva-controladora) | Restaurar el backup en la nueva controladora |
| [3](#3-habilitar-el-acceso-ssh-en-la-controladora-antigua) | Habilitar el acceso SSH |
| [4](#4-reasignar-dispositivos-a-la-nueva-controladora) | Reasignar dispositivos a la nueva controladora |
| [5](#5-verificar-conexión-en-la-nueva-controladora) | Verificar conexión en la nueva controladora |
| [6](#6-eliminar-el-dispositivo-de-la-controladora-antigua) | Eliminar el dispositivo de la controladora antigua |
| [7](#7-confirmar-la-conexión-en-la-nueva-controladora) | Confirmar la conexión final |
| [Notas Finales](#notas-finales) | Consideraciones adicionales |

## 1. Realizar Backup de la Controladora Antigua

1. Accede a la controladora antigua desde el navegador:  
   `https://controladora-antigua.local:8443`

2. Ve a la sección **Backup** o **Respaldo**.

3. Descarga el archivo de respaldo.

4. Guarda el archivo en un lugar seguro.

<img width="416" height="338" alt="image" src="https://github.com/user-attachments/assets/cf51d000-fe51-46d1-95ca-959b43050999" />

> Recomendación: nombra el archivo de backup con la fecha y hora para facilitar futuras restauraciones.

## 2. Restaurar el Backup en la Nueva Controladora

La nueva controladora se encuentra funcionando en un contenedor Docker. Asegúrate de que la versión sea igual o superior a la de la controladora antigua.

1. Accede a la nueva controladora:  
   `https://nueva-controladora.local:5001/`

2. Verifica la versión instalada.

3. Ingresa a la interfaz de administración:  
   `https://controladora-nueva.local:8443`

4. Restaura el archivo de backup descargado anteriormente.

> Nota: La restauración puede tardar unos minutos. No cierres la ventana del navegador durante el proceso.

## 3. Habilitar el Acceso SSH en la Controladora Antigua

1. Ve a **Device Settings > Device Authentication**.
<img width="913" height="370" alt="image" src="https://github.com/user-attachments/assets/186ed83e-1b61-41a5-8078-6312f59ad0df" />

2. Activa la opción **Enable SSH**.

3. Define un usuario y contraseña para conectarte por SSH a los dispositivos.
<img width="341" height="859" alt="image" src="https://github.com/user-attachments/assets/a31c0cbd-a49e-4b1e-bc88-4e436f4e289a" />

> Este paso es importante para poder reasignar los dispositivos manualmente si es necesario.

## 4. Reasignar Dispositivos a la Nueva Controladora

1. Conéctate por SSH a cada dispositivo:  
   `ssh usuario@IP-del-dispositivo`

2. Verifica la URL actual de la controladora:  
   `info`

3. Cambia la URL con el siguiente comando:  
   `set-inform http://controladora-nueva.local:8080/inform`
<img width="957" height="790" alt="image" src="https://github.com/user-attachments/assets/531e8da2-3a82-4357-944d-7be6b974aea0" />

4. Espera unos segundos

5. Para ver si se ha conectado bien podemos revisar logs en paralelo, en unos segundos ya estará conectado lo veremos reflejado en la nueva controladora
<img width="525" height="36" alt="image" src="https://github.com/user-attachments/assets/952ead65-73d4-4ad7-b757-b2b8a910163e" />


## 5. Verificar Conexión en la Nueva Controladora

1. Accede nuevamente a:  
   `https://controladora-nueva.local:8443`

2. Observa los registros o la vista de dispositivos.

3. Verifica que el dispositivo aparezca como **conectado**.

## 6. Eliminar el Dispositivo de la Controladora Antigua

1. El dispositivo debería mostrarse como **desconectado** en la controladora antigua.

2. Selecciónalo y haz clic en **Remove** para eliminarlo de forma definitiva.
<img width="317" height="775" alt="image" src="https://github.com/user-attachments/assets/031ec0a2-6c3b-4378-b007-ae77f1aa7e88" />

> Esto ayuda a evitar duplicados y mantener un entorno limpio.

## 7. Confirmar la Conexión en la Nueva Controladora

1. Accede nuevamente a la nueva controladora:  
   `https://controladora-nueva.local:8443`

2. Asegúrate de que todos los dispositivos estén conectados y funcionando correctamente.

## Notas Finales

- En caso de fallo al intentar aprovisionar la nueva URL, de forma automática realizará la petición contra la antigua controladora.
- Una vez validada la migración, puedes desinstalar o apagar la controladora antigua.

