# Dominio con Active Directory en Windows Server 2022

Proyecto de laboratorio: un controlador de dominio con la estructura de una empresa pequeña, con usuarios por departamento, carpetas compartidas con permisos y políticas de grupo.

![Windows Server](https://img.shields.io/badge/Windows_Server_2022-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=for-the-badge)
![VirtualBox](https://img.shields.io/badge/VirtualBox-21416B?style=for-the-badge&logo=virtualbox&logoColor=white)

## Objetivo

Montar desde cero un dominio de Active Directory y gestionarlo como lo haría un técnico de sistemas: crear la estructura de la organización, dar acceso a cada departamento solo a sus recursos y aplicar políticas de seguridad centralizadas.

## Entorno

| Elemento | Detalle |
|---|---|
| Hipervisor | VirtualBox |
| Servidor | `SRV-DC01`, Windows Server 2022 Standard Evaluation (Experiencia de escritorio) |
| Recursos | 4 GB de RAM, 2 procesadores, disco de 50 GB |
| Red | Adaptador 1 en NAT y adaptador 2 en red interna `red-lab` |
| IP del servidor | `192.168.10.10/24`, con DNS apuntando a sí mismo |
| Dominio | `empresa.local` |

## Estructura de la empresa

Tres departamentos, cada uno con su unidad organizativa (OU), dos usuarios y un grupo de seguridad.

| OU | Usuarios | Grupo |
|---|---|---|
| Administracion | `lgomez`, `msoler` | `GG_Administracion` |
| Ventas | `cruiz`, `pvidal` | `GG_Ventas` |
| IT | `jpuig`, `amas` | `GG_IT` |

## Desarrollo paso a paso

### 1. Creación de la máquina virtual

Máquina `SRV-DC01` con 4 GB de RAM, 2 procesadores y 50 GB de disco, sin instalación desatendida para hacer el proceso a mano.

![Creación de la VM](ad-domain/capturas/01-crear-vm.png)

Dos adaptadores de red: el NAT para tener salida a internet y la red interna `red-lab` para la red del laboratorio.

![Configuración de red](ad-domain/capturas/02-configuracion-red.png)

### 2. Instalación de Windows Server

Edición Windows Server 2022 Standard Evaluation con Experiencia de escritorio.

![Selección de edición](ad-domain/capturas/03-instalacion-edicion.png)

![Escritorio del servidor](ad-domain/capturas/04-escritorio-servidor.png)

### 3. IP fija y nombre del servidor

Un controlador de dominio necesita una IP que no cambie. Configuré `192.168.10.10/24` en el adaptador de la red interna, con el DNS apuntando a `127.0.0.1`, porque el propio servidor será el DNS del dominio.

![IP fija](ad-domain/capturas/05-ip-fija.png)

Cambié el nombre del equipo a `SRV-DC01` y reinicié.

![Nombre del equipo](ad-domain/capturas/06-nombre-equipo.png)

### 4. Instalación de Active Directory y creación del dominio

Instalé el rol **Servicios de dominio de Active Directory** y promocioné el servidor a controlador de dominio, creando un bosque nuevo llamado `empresa.local`.

![Instalación del rol AD DS](ad-domain/capturas/07-instalacion-rol-adds.png)

![Asistente de configuración del dominio](ad-domain/capturas/08-asistente-dominio.png)

Tras el reinicio, el dominio aparece en **Usuarios y equipos de Active Directory**.

![Dominio creado](ad-domain/capturas/09-dominio-creado.png)

### 5. Unidades organizativas, usuarios y grupos

Creé las tres OU, los seis usuarios y un grupo de seguridad global por departamento, añadiendo cada usuario al grupo de su departamento.

![Unidades organizativas](ad-domain/capturas/10-unidades-organizativas.png)

![Usuarios creados](ad-domain/capturas/11-usuarios-creados.png)

![Miembros de un grupo](ad-domain/capturas/12-grupo-miembros.png)

### 6. Carpetas compartidas y permisos

Una carpeta por departamento dentro de `C:\Empresa`.

![Carpetas creadas](ad-domain/capturas/13-carpetas-creadas.png)

Cada carpeta usa dos capas de permisos:

- **Permisos de recurso compartido:** se quita el acceso a *Todos* y se da *Control total* solo al grupo del departamento.
- **Permisos NTFS:** se deshabilita la herencia, se eliminan las entradas del grupo *Usuarios* y se da *Modificar* únicamente al grupo del departamento. Administradores y SYSTEM mantienen el control total.

| Carpeta | Grupo con acceso | Permiso NTFS |
|---|---|---|
| `C:\Empresa\Administracion` | `GG_Administracion` | Modificar |
| `C:\Empresa\Ventas` | `GG_Ventas` | Modificar |
| `C:\Empresa\IT` | `GG_IT` | Modificar |

![Permisos del recurso compartido](ad-domain/capturas/14-permisos-compartir.png)

![Permisos de seguridad NTFS](ad-domain/capturas/15-permisos-seguridad.png)

### 7. Directivas de grupo (GPO)

| GPO | Vinculada a | Qué hace |
|---|---|---|
| `GPO_Ventas_BloquearPanelControl` | OU Ventas | Prohíbe el acceso al Panel de control y a Configuración |
| `GPO_Ventas_UnidadRed` | OU Ventas | Asigna la carpeta `\\SRV-DC01\Ventas` como unidad `Z:` |
| `GPO_Administracion_UnidadRed` | OU Administracion | Asigna `\\SRV-DC01\Administracion` como unidad `Z:` |
| `GPO_IT_UnidadRed` | OU IT | Asigna `\\SRV-DC01\IT` como unidad `Z:` |

El bloqueo del Panel de control solo se aplica a Ventas. IT queda sin restricción, porque es el departamento técnico.

![GPO del Panel de control](ad-domain/capturas/16-gpo-panel-control.png)

![GPO de unidad de red](ad-domain/capturas/17-gpo-unidad-red.png)

![GPO vinculadas a cada OU](ad-domain/capturas/18-gpo-vinculadas.png)

## Comprobaciones

### Qué GPO recibe cada usuario

Con el **Modelado de directivas de grupo** simulé qué políticas recibiría cada usuario.

- `cruiz` (Ventas) recibe `GPO_Ventas_BloquearPanelControl` y `GPO_Ventas_UnidadRed`.

![Modelado para cruiz](ad-domain/capturas/19-modelado-cruiz.png)

- `jpuig` (IT) recibe solo `GPO_IT_UnidadRed`, sin el bloqueo del Panel de control.

![Modelado para jpuig](ad-domain/capturas/20-modelado-jpuig.png)

### Acceso a las carpetas

Con la pestaña **Acceso efectivo** comprobé los permisos reales de `cruiz`.

- En `C:\Empresa\Ventas` tiene permisos de Modificar.

![Acceso de cruiz a Ventas](ad-domain/capturas/21-acceso-cruiz-ventas.png)

- En `C:\Empresa\IT` no tiene ningún permiso.

![Acceso de cruiz a IT](ad-domain/capturas/22-acceso-cruiz-it.png)

## Limitaciones y mejoras

No hay un equipo cliente unido al dominio. Probé a importar dos imágenes ya hechas de Windows 10 y Windows 11, pero ninguna llegaba a arrancar en mi entorno. Por eso las comprobaciones se hicieron en el servidor, con simulación de las GPO y acceso efectivo a las carpetas, y no iniciando sesión desde un cliente.

Como mejora, queda crear un cliente Windows desde ISO, unirlo al dominio e iniciar sesión con un usuario de Ventas para ver en vivo la unidad `Z:` y el bloqueo del Panel de control.

## Lo que he aprendido

- Montar un controlador de dominio y su DNS desde cero.
- Organizar usuarios en OU y grupos de seguridad.
- Dar permisos por grupo (recurso compartido y NTFS) en lugar de por usuario.
- Aplicar políticas con GPO y comprobar su efecto con el modelado de directivas.

## Estructura del repositorio

```
README.md
ad-domain/
└── capturas/
```
