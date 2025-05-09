# Documentación UML

## Diagrama de Casos de Uso

![Captura de pantalla 2025-05-08 202853](https://github.com/user-attachments/assets/981ed428-76ad-4dee-9a31-2d442822a181)

**Explicación**  
En este diagrama de casos de uso doy a conocer las interacciones entre el administrador y el alumno, en este caso cuando el alumno inicia sesión, luego de iniciar sesión o registrarse puede haber dos casos, si ingreso un correo electrónico institucional y por lo tanto puede entrar al sistema, o bien ingresa un correo que no es institucional y no le deja entrar al sistema, el alumno puede consultar la disponibilidad de las aulas y el administrador le dirá si están disponibles o no, y cuando el usuario haga la reservación el administrador la pueda rechazar o denegar 

---

## Diagrama de Actividades

![Captura de pantalla 2025-05-08 202842](https://github.com/user-attachments/assets/23b6c50c-cc2a-4852-ac44-f6b2b5c439d8)


**Explicación**  
El usuario pide ver los horarios de un aula, el administrador comprueba los horarios y se los manda al alumno, cuando el alumno ve los horarios decide si hace o no una reservación, si hace la reservación se le notificara al administrador y este decidirá si aceptarla o no, si la acepta se hace la reservación y si no se le notifica al alumno. El alumno puede canelar la reservación también 

---

## Diagrama Entidad-Relación

![EntidadYRelacion](https://github.com/user-attachments/assets/f22f4502-2e71-43a4-8e5d-0ac48c478991)



**Explicación**  
Caja de ESTUDIANTE :: Aquí guardamos a quien pide la reserva: su id, su nombre y su email cada estudiante puede hacer muchas reservas, o sea, puede pedir varias aulas a lo largo del tiempo

Caja de AULA :: Es la descripción de cada salón: un id único, su nombre, la capacidad (cuántas personas entran) y la ubicación, un aula también puede aparecer en muchas reservas, porque varios estudiantes la pueden querer en distintos momentos

Caja de RESERVA :: Este es el corazón del sistema. Para cada petición almacenamos: Un id de reserva (para diferenciarla) fecha_inicio y fecha_fin (cuándo empieza y termina la ocupación) estado: pone “PENDIENTE” al principio, luego pasará a “APROBADA” o “RECHAZADA”. Dos referencias (FK): el id_estudiante que solicitó y el id_aula que reservó, cada reserva pertenece exactamente a un estudiante y a un aula

Caja de ADMINISTRADOR :: Representa a la persona que revisa las reservas, tiene su id, nombre y email, un administrador puede procesar (aprobar o rechazar) muchas reservas, pero cada reserva la gestionará solo un administrador de datos

---


