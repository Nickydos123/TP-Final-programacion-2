# Sistema de Administración de Hotel

Aplicación de consola en Java para administrar habitaciones, reservas, check-in/check-out y pasajeros de un hotel, con persistencia en archivos **JSON**.

Proyecto académico grupal de la cátedra **Programación 2** — Tecnicatura Superior en Programación, UTN Facultad Regional Mar del Plata (2025).

---

## Funcionalidades

- **Usuarios con roles**: administrador y recepcionista, con permisos diferenciados.
- **Habitaciones**: alta y baja, con tipo y estado (disponible, ocupada, en limpieza, en reparación, en desinfección), informando el motivo cuando no está disponible.
- **Reservas**: registro y consulta de disponibilidad para un período determinado, con detección de conflictos entre reservas.
- **Check-in y check-out** de pasajeros.
- **Listados**: habitaciones ocupadas con sus ocupantes, habitaciones disponibles y habitaciones fuera de servicio.
- **Informe de pasajeros**: nombre, DNI, origen y domicilio de origen, con historial de estadías en el hotel.
- **Persistencia en JSON** y **backups** de los datos.

## Stack

| Componente | Tecnología |
|---|---|
| Lenguaje | Java (JDK 21+) |
| Persistencia | Archivos JSON con la librería `org.json` |
| Modelado | Diagrama UML de clases |
| IDE | IntelliJ IDEA |

## Estructura del proyecto

```
src/
├── main/Main.java             # Punto de entrada
├── modelo/                    # Entidades y lógica del dominio
│   ├── Persona (abstracta), Usuario, Administrador, Recepcionista
│   ├── Hotel, Habitacion, Reserva, Estadia
│   ├── Sistema, Menu, Backupper, SistemBackupper
├── interfaces/                # 8 interfaces de capacidad
│   ├── IRegistraReservas, IHacerCheckInyCheckOut, IManejaUsuarios,
│   │   ICambiaEstadoHabitacion, IAgrega_Quita_Habitaciones,
│   │   IMuestraDatoHotel, IHaceBackUps, ItoJson_fromJson
├── enums/                     # EestadoHabitacion, EtipoHabitacion
├── exceptions/                # 10 excepciones propias del dominio
└── persistentes/JsonUtiles    # Lectura y escritura de JSON
```

## Diseño

El trabajo aplica los cuatro pilares de la programación orientada a objetos:

- **Abstracción**: `Persona` es una clase abstracta de la que heredan `Usuario`, `Administrador` y `Recepcionista`.
- **Herencia**: la jerarquía de usuarios y de estados del hotel.
- **Polimorfismo**: las interfaces de capacidad permiten tratar distintos objetos a través del mismo contrato.
- **Encapsulamiento**: atributos privados con acceso controlado por métodos.

**Decisiones de diseño**

- **Interfaces de capacidad** (`IRegistraReservas`, `IHacerCheckInyCheckOut`, …) en lugar de una interfaz única: cada clase declara exactamente lo que sabe hacer, y `Sistema` compone esas capacidades.
- **Excepciones propias** (`ExceptionReservaConflicto`, `ExceptionHabitacionNoDisponible`, `ExceptionUsuarioNoAutorizado`, …) en vez de códigos de error: el flujo normal queda separado del manejo de casos inválidos.
- **Persistencia desacoplada** en `JsonUtiles`, de modo que las entidades se serializan a través de `ItoJson_fromJson` sin conocer el mecanismo de guardado.
- **Backups** encapsulados en `Backupper` / `SistemBackupper` para no mezclar la copia de seguridad con la lógica del hotel.

## Cómo ejecutarlo

1. Requisitos: **JDK 21+**.
2. Clonar el repositorio y abrirlo en IntelliJ IDEA.
3. Agregar la librería **`org.json`** al proyecto (*File → Project Structure → Libraries*).
4. Ejecutar `src/main/Main.java`.

## Limitaciones conocidas

- Interfaz de consola: sin GUI ni API.
- Persistencia en archivos locales, sin base de datos ni control de concurrencia.
- Sin tests automatizados.

## Autores

Trabajo práctico grupal — cátedra Programación 2, UTN FRM.
