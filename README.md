# Inventario y ventas para servicios de enfermería (Android)

![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Cloud%20Firestore-FFCA28?logo=firebase&logoColor=black)

Aplicación Android que hice para que mi madre administre los servicios de enfermería que ofrece: registra servicios con su precio, arma ventas con un carrito y consulta el historial. Los datos se sincronizan en la nube con Cloud Firestore.

<p>
  <img src="https://user-images.githubusercontent.com/64045193/182513495-a246dbb0-69fc-41e8-9bd1-7bfd0be9af32.jpeg" width="220" alt="Ingreso"/>
  <img src="https://user-images.githubusercontent.com/64045193/182513497-f5a9dad6-2030-47f3-a026-64e72bcc5725.jpeg" width="220" alt="Opciones"/>
  <img src="https://user-images.githubusercontent.com/64045193/182513499-33105fce-c5eb-46aa-b41d-91fae7e63697.jpeg" width="220" alt="Servicios"/>
</p>

## Funciones

- **Ingreso** con panel de acceso.
- **Servicios:** alta de servicios con nombre, descripción y precio.
- **Venta:** carrito con los servicios elegidos, datos del paciente (cédula, nombres y apellidos) y precio final.
- **Consultas:** historial de ventas en una lista (`RecyclerView`) actualizada en tiempo real desde Firestore.

## Ejecutar

1. Abre `InventarioApp/` en Android Studio.
2. Para usar tu propio proyecto de Firebase, reemplaza `app/google-services.json`.
3. Ejecuta en un emulador o dispositivo.
