# Vínculo

Aplicación web para conectar empresas que ofrecen equipamiento informático con instituciones que necesitan recibirlo. La plataforma permite publicar donaciones, registrar solicitudes, encontrar coincidencias entre ambas y gestionar las asignaciones.

## Funcionalidades

### Empresas
- Registro e inicio de sesión con cuenta de empresa.
- Gestión de los datos de la organización y su domicilio.
- Registro de donaciones de equipamiento, con descripción, fotografía y cantidades por tipo.
- Consulta y seguimiento del estado de las donaciones.
- Búsqueda de solicitudes compatibles según los tipos de equipamiento requeridos.
- Visualización de instituciones y distancias en un mapa.
- Asignación total o parcial de equipamiento a una solicitud.
- Cancelación de donaciones y asignaciones, según su estado.

### Instituciones
- Registro e inicio de sesión con cuenta de institución.
- Gestión de los datos institucionales y del domicilio.
- Creación y edición de solicitudes de equipamiento.
- Consulta del estado de las solicitudes y de su historial de observaciones.
- Seguimiento de las asignaciones y de los equipamientos que continúan pendientes.

### Administración
- Panel de administración.
- Gestión de usuarios y activación/desactivación de cuentas.
- Consulta y administración de empresas e instituciones.
- Consulta de solicitudes, donaciones y asignaciones.
- Visualización de información y estados de las operaciones.

## Tecnologías

- **C#**
- **.NET 10 / ASP.NET Core MVC**
- **Entity Framework Core 10**
- **SQL Server**
- **ASP.NET Core Identity** para autenticación y roles.
- **Razor Views** para las vistas del lado del servidor.
- **Bootstrap**, HTML, CSS y JavaScript para la interfaz.
- **Leaflet** para los mapas interactivos.
- **OpenStreetMap** como proveedor de mapas.
- **Nominatim** para geocodificación y geocodificación inversa.

## Lógica de coincidencias y asignaciones

La búsqueda de coincidencias toma las donaciones disponibles de una empresa y las compara con solicitudes pendientes que requieren al menos uno de los mismos tipos de equipamiento.

Los resultados se ordenan por distancia geográfica entre el domicilio de la empresa y el de la institución. La distancia se calcula a partir de las coordenadas almacenadas, mediante la fórmula de Haversine.

Al confirmar una asignación, el sistema:
- Asigna las cantidades compatibles entre la donación y la solicitud.
- Actualiza los estados de ambas operaciones.
- Si la asignación es parcial, genera una nueva solicitud con los elementos que quedaron pendientes y/o una nueva donación con los elementos sobrantes.
- Registra observaciones para mantener el historial de los cambios.
- Ejecuta las modificaciones relacionadas dentro de una transacción de base de datos.

## Modelo de dominio

Las principales entidades del sistema son:

| Entidad | Responsabilidad |
|---|---|
| `Usuario` | Cuenta, estado de actividad y tipo de usuario. |
| `Empresa` | Datos de la empresa que publica donaciones. |
| `Institucion` | Datos de la institución que solicita equipamiento. |
| `Domicilio` | Dirección y coordenadas geográficas de una organización. |
| `Donacion` | Publicación de equipamiento disponible. |
| `DetalleDonacion` | Tipo y cantidad de cada equipamiento ofrecido. |
| `Solicitud` | Pedido de equipamiento realizado por una institución. |
| `DetalleSolicitud` | Tipo y cantidad de cada equipamiento solicitado. |
| `Asignacion` | Relación entre una donación y una solicitud. |
| `Observacion` | Historial de eventos asociados a donaciones, solicitudes y asignaciones. |

### Tipos de equipamiento

- Notebook
- Monitor
- Estabilizador
- All-in-One
- Mini PC
- Desktop

### Estados principales

- **Donación:** Disponible, Asignada, Entregada, Cancelada.
- **Solicitud:** Pendiente, En coordinación, Concretada, Cancelada.
- **Asignación:** Activa, Concretada, Cancelada.

## Estructura del proyecto

```text
vinculo/
├── Vinculo.slnx
└── Vinculo/
    ├── Controllers/       # Controladores MVC
    ├── Data/              # DbContext y carga inicial de datos
    ├── Migrations/        # Migraciones de Entity Framework Core
    ├── Models/            # Entidades, enums y ViewModels
    ├── Services/          # Almacenamiento de imágenes y geocodificación
    ├── Utils/             # Utilidades geográficas
    ├── Views/             # Vistas Razor organizadas por módulo
    ├── wwwroot/           # CSS, JavaScript, librerías y archivos estáticos
    ├── appsettings.json   # Configuración de la aplicación
    └── Program.cs         # Configuración e inicio de la aplicación
```

## Requisitos

- .NET SDK 10.0.
- SQL Server (por ejemplo, SQL Server Express).
- Una herramienta para administrar SQL Server, como SQL Server Management Studio (opcional).
- Entity Framework Core CLI (`dotnet-ef`).

## Configuración y ejecución

### 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
cd vinculo
```

### 2. Configurar la conexión a SQL Server

La cadena de conexión se encuentra en `Vinculo/appsettings.json`, bajo `ConnectionStrings:VinculoDbContext`.

Configuración incluida en el proyecto:

```json
{
  "ConnectionStrings": {
    "VinculoDbContext": "Server=.\\SQLEXPRESS;Database=VinculoDb;Integrated Security=true;TrustServerCertificate=true;"
  }
}
```

Ajustá el servidor y el método de autenticación según tu instalación de SQL Server. Si necesitás usar credenciales, no las publiques en el repositorio: utilizá User Secrets o variables de entorno.

### 3. Instalar Entity Framework Core CLI

Si todavía no tenés instalada la herramienta:

```bash
dotnet tool install --global dotnet-ef
```

### 4. Restaurar dependencias y crear la base de datos

Desde la carpeta que contiene `Vinculo.slnx`:

```bash
dotnet restore
dotnet ef database update --project Vinculo/Vinculo.csproj
```

El proyecto incluye migraciones de Entity Framework Core para crear y actualizar el esquema de la base de datos.

### 5. Ejecutar la aplicación

```bash
dotnet run --project Vinculo/Vinculo.csproj
```

También podés abrir `Vinculo.slnx` con Visual Studio y ejecutar el proyecto desde el IDE.

## Cuentas de prueba

Al iniciar la aplicación, `DbSeeder` crea los roles y, si no existen, usuarios de prueba:

| Perfil | Usuario | Contraseña |
|---|---|---|
| Administrador | `admin@vinculo.com` | `Admin123` |
| Empresa | `empresa@vinculo.com` | `Empresa123` |
| Institución | `institucion@vinculo.com` | `Institucion123` |

El seeder también genera los registros de empresa e institución asociados a las cuentas de prueba.

> **Importante:** estas credenciales son únicamente para desarrollo y demostración. La política de contraseñas configurada actualmente también está simplificada para facilitar las pruebas.

## Integraciones y consideraciones

- La búsqueda y conversión de direcciones utiliza el servicio público **Nominatim** de OpenStreetMap.
- Los mapas se renderizan con **Leaflet** y utilizan teselas de OpenStreetMap.
- Para cargar los mapas y consultar geocodificación se necesita conexión a Internet.
- Las imágenes de las donaciones se guardan en `wwwroot/uploads/`; la base de datos conserva la ruta relativa del archivo. En un despliegue, hay que contemplar la persistencia y el respaldo de ese directorio.

## Demo

[Ver demostración de Vínculo](https://drive.google.com/file/d/1McGU_XyLAnDbsOFJwgECs5AQD6ILjVJr/view?usp=sharing)

## Autoría

Proyecto desarrollado con fines académicos y de práctica de desarrollo web con C# y ASP.NET Core MVC.
