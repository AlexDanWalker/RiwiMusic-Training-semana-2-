# RiwiMusic

Sistema de consola en C# para la gestión de conciertos, clientes y compras de tiquetes.

---

## Descripción

RiwiMusic es una aplicación de consola desarrollada en C# que permite gestionar conciertos, clientes y la compra de tiquetes. Ofrece funcionalidades para registrar, listar, editar y eliminar conciertos y clientes, así como para gestionar las compras de tiquetes. Además, incluye consultas avanzadas para obtener estadísticas y reportes útiles sobre los conciertos y clientes.

---

## Entregables

1. **Implementación del sistema RiwiMusic en C# consola.**  
2. **Justificación de cómo se aplicó la Programación Orientada a Objetos (POO).**  
3. **Diagrama de Clases UML.**  
4. **Diagrama de Casos de Uso UML.**

---

## Justificación de la Programación Orientada a Objetos (POO)

En este proyecto, aplicamos la Programación Orientada a Objetos para organizar y estructurar el código de forma modular, lógica y mantenible. La POO se basa en cuatro pilares: **encapsulamiento**, **herencia**, **polimorfismo** y **abstracción**. En RiwiMusic, se destacan principalmente la **abstracción** y el **encapsulamiento**.

### Abstracción

Creamos clases que representan entidades del mundo real, tales como `Cliente`, `Concierto`, `Compra` y servicios asociados para operar sobre ellas (`ClienteService`, `ConciertoService`, `CompraService`). Estas clases encapsulan atributos (datos) y métodos (comportamientos) relevantes para cada entidad, permitiendo modelar la realidad de forma sencilla y coherente. Por ejemplo, la clase `Concierto` abstrae un concierto con propiedades como nombre, ciudad, fecha y precio, y métodos para registrar, editar o listar conciertos.

### Encapsulamiento

Agrupamos los datos y las operaciones que los manipulan dentro de clases, protegiendo la integridad de la información y limitando el acceso directo a los atributos. Por ejemplo, la clase `Cliente` contiene atributos como `Id`, `Nombre` y `Correo`, y métodos para registrar o editar clientes, asegurando que cualquier cambio en sus datos pase por controles definidos. Esto facilita el mantenimiento, mejora la seguridad del código y evita manipulación indebida de los datos.

---

## Cómo usar el sistema

1. Clona este repositorio o descarga el código fuente.  
2. Abre el proyecto en tu IDE favorito (JetBrains Rider, VS Code con C#).  
3. Compila y ejecuta el archivo `Program.cs`.  
4. Interactúa con el menú de consola para gestionar conciertos, clientes y compras.  
5. Explora las consultas avanzadas para obtener reportes y estadísticas.

---

## Estructura del proyecto

- **Models/**  
  Contiene las clases que representan las entidades: `Cliente`, `Concierto`, `Compra`.

- **Services/**  
  Contiene la lógica para la gestión de cada entidad: `ClienteService`, `ConciertoService`, `CompraService`, `ConsultasService`.

- **Program.cs**  
  Archivo principal con el menú interactivo y la lógica de ejecución.

---

## Diagramas UML

 Diagrama de Clases UML: <img width="734" height="521" alt="Captura desde 2025-09-19 07-38-06" src="https://github.com/user-attachments/assets/d19d9db8-4657-414c-8f45-52088b1e529b" />

 Casos de Uso UML: <img width="831" height="567" alt="image" src="https://github.com/user-attachments/assets/faf523ec-6e0e-41f0-8683-9fb8ec3b9e30" />
<img width="829" height="528" alt="image" src="https://github.com/user-attachments/assets/f0cd5de0-e01f-4a5f-8560-0663b0ff6f71" />



# 1. Gestión de Conciertos

- Registrar Concierto: Permite crear un nuevo concierto con sus detalles (nombre, ciudad, fecha, precio).

- Listar Conciertos: Muestra todos los conciertos registrados.

- Editar Concierto: Modifica los datos de un concierto existente.

- Eliminar Concierto: Elimina un concierto de la base de datos.

# 2. Gestión de Clientes

- Registrar Cliente: Permite crear un nuevo cliente con sus datos (nombre, correo).

- Listar Clientes: Muestra la lista de clientes registrados.

- Editar Cliente: Permite modificar los datos de un cliente.

- Eliminar Cliente: Elimina un cliente registrado.

# 3. Gestión de Tiquetes (Compras)

- Registrar Compra: Registra la compra de tiquetes por un cliente para un concierto específico.

- Listar Compras: Muestra todas las compras realizadas.

- Editar Compra: Permite modificar los detalles de una compra (cantidad, concierto, cliente).

- Eliminar Compra: Elimina una compra registrada.

# 4. Historial de Compras por Cliente

- Mostrar Historial: Muestra todas las compras realizadas por un cliente específico.

# 5. Consultas Avanzadas

- Conciertos por Ciudad: Consulta los conciertos disponibles en una ciudad específica.

- Conciertos por Rango de Fechas: Consulta los conciertos que se realizarán dentro de un rango de fechas determinado.

- Concierto con Más Tiquetes Vendidos: Identifica el concierto con mayor cantidad de tiquetes vendidos.

- Ingresos Totales de un Concierto: Calcula el total de ingresos generados por las ventas de tiquetes de un concierto.

- Cliente con Más Compras Realizadas: Identifica al cliente que ha comprado más tiquetes.

---

## Autor

Daniel ALexander Ariza Mendez (Disruptech) - [Danteariza85@gmail.com]

