# DIAGRAMA UML UNIFICADO - SISTEMA DE ADOPCIÓN DE MASCOTAS

## 1. Introducción

Este diagrama UML unificado combina las mejores características de múltiples diseños para proporcionar una arquitectura completa y robusta del sistema de adopción de mascotas. El diagrama implementa principios de diseño orientado a objetos incluyendo herencia, encapsulación y relaciones bien definidas entre clases.

## 2. Mejoras del Diagrama Unificado

El diagrama unificado incorpora las siguientes mejoras arquitectónicas:

- **Jerarquía de Herencia**: Implementa una clase abstracta Usuario de la cual heredan Adoptante y Veterinario, promoviendo la reutilización de código y un diseño más limpio.

- **Proceso de Adopción Completo**: Incluye SolicitudAdopcion como paso previo a la adopción, permitiendo un flujo más realista del proceso.

- **Seguimiento Estructurado**: Añade la clase SeguimientoAdopcion para gestionar revisiones periódicas post-adopción de manera organizada.

- **Gestión de Vacunas Mejorada**: Separa Vacuna como clase independiente dentro de RegistroVacunacion, permitiendo mejor control y trazabilidad.

- **Historial Centralizado**: Implementa HistorialAdopcion como clase dedicada para mantener un registro completo de adopciones y devoluciones.

## 3. Arquitectura de Clases

### 3.1. Jerarquía de Usuario

#### Usuario (Clase Abstracta)

**Responsabilidad**: Clase base abstracta que define los atributos y comportamientos comunes para todos los tipos de usuarios del sistema.

**Atributos**:
- `idUsuario`: Identificador único del usuario
- `nombre`: Nombre del usuario
- `email`: Correo electrónico
- `telefono`: Número de contacto

**Métodos**:
- `iniciarSesion()`: Autenticación en el sistema
- `cerrarSesion()`: Cierre de sesión
- `actualizarPerfil()`: Actualización de datos personales

---

#### Adoptante

**Hereda de**: Usuario

**Responsabilidad**: Representa a las personas interesadas en adoptar mascotas y gestiona sus adopciones.

**Atributos adicionales**:
- `idAdoptante`: Identificador único del adoptante
- `apellido`: Apellido del adoptante
- `direccion`: Dirección de residencia
- `tipoVivienda`: Casa o apartamento
- `tieneHijos`: Indica si tiene hijos
- `tieneOtrasMascotas`: Indica si tiene otras mascotas
- `preferencias`: Array con preferencias de adopción

**Métodos específicos**:
- `solicitarAdopcion(mascota)`: Crear solicitud de adopción
- `iniciarConvivenciaPrueba(mascota)`: Iniciar período de prueba
- `confirmarAdopcion(mascota)`: Confirmar adopción definitiva
- `devolverMascota(mascota)`: Devolver mascota al refugio
- `actualizarInfoMascota(mascota)`: Actualizar información post-adopción
- `dejarReseña(mascota)`: Escribir reseña de la mascota

---

#### Veterinario

**Hereda de**: Usuario

**Responsabilidad**: Representa a los veterinarios asociados a los refugios, encargados del seguimiento médico post-adopción.

**Atributos adicionales**:
- `idVeterinario`: Identificador único del veterinario
- `apellido`: Apellido del veterinario
- `especialidades`: Array con áreas de especialización
- `disponibilidad`: Horarios disponibles
- `idRefugio`: Refugio al que pertenece

**Métodos específicos**:
- `registrarEventoMedico(mascota, evento)`: Registrar evento médico
- `aplicarVacuna(mascota, vacuna)`: Administrar vacuna
- `realizarSeguimiento(adopcion)`: Realizar seguimiento post-adopción
- `actualizarRegistroVacunacion(mascota)`: Actualizar historial de vacunas
- `agendarRevision(adopcion)`: Programar revisión
- `verMascotasAsignadas()`: Ver mascotas bajo su cuidado

---

### 3.2. Clases Core del Sistema

#### Mascota

**Responsabilidad**: Gestiona toda la información relacionada con cada mascota del sistema.

**Atributos**:
- `idMascota`: Identificador único de la mascota
- `nombre`: Nombre de la mascota
- `especie`: Perro, gato, etc.
- `raza`: Raza específica
- `edad`: Edad en años
- `sexo`: Macho o hembra
- `tamaño`: Pequeño, mediano, grande
- `temperamento`: Descripción del comportamiento
- `necesidadesEspeciales`: Cuidados especiales requeridos
- `fotos`: Array de fotografías
- `historiaLlegada`: Cómo llegó al refugio
- `fechaLlegada`: Fecha de ingreso al refugio
- `estado`: Disponible, en adopción, adoptado
- `idRefugio`: Refugio donde se encuentra

**Métodos**:
- `actualizarEstado(estado)`: Cambiar estado de disponibilidad
- `agregarEventoMedico(evento)`: Registrar evento médico
- `agregarFoto(foto)`: Añadir fotografía
- `obtenerHistorialAdopciones()`: Obtener historial completo
- `obtenerHistorialMedico()`: Obtener registros médicos

---

#### Refugio

**Responsabilidad**: Administra el refugio y coordina todas sus operaciones.

**Atributos**:
- `idRefugio`: Identificador único del refugio
- `nombre`: Nombre del refugio
- `ciudad`: Ciudad donde se ubica
- `direccion`: Dirección física
- `telefono`: Teléfono de contacto
- `email`: Correo electrónico
- `fotos`: Array de fotografías del refugio
- `videos`: Array de videos del refugio
- `descripcion`: Descripción del refugio

**Métodos**:
- `registrarMascota(mascota)`: Dar de alta nueva mascota
- `actualizarPerfilMascota(mascota)`: Actualizar información
- `gestionarSolicitudAdopcion(solicitud)`: Procesar solicitud
- `asignarVeterinario(adopcion)`: Asignar veterinario a adopción
- `generarReporte(tipo)`: Generar reportes estadísticos
- `organizarEvento(evento)`: Crear eventos del refugio

---

### 3.3. Proceso de Adopción

#### SolicitudAdopcion

**Responsabilidad**: Gestiona las solicitudes de adopción antes de que se concreten. Permite evaluación y aprobación.

**Atributos**:
- `idSolicitud`: Identificador único de la solicitud
- `idMascota`: Mascota solicitada
- `idAdoptante`: Adoptante que solicita
- `fechaSolicitud`: Fecha de la solicitud
- `estado`: Pendiente, aprobada, rechazada
- `motivacion`: Razones para adoptar
- `documentos`: Array de documentos adjuntos

**Métodos**:
- `aprobar()`: Aprobar la solicitud
- `rechazar(motivo)`: Rechazar con justificación
- `solicitarMasInfo()`: Pedir información adicional
- `evaluarCompatibilidad()`: Evaluar compatibilidad

---

#### Adopción

**Responsabilidad**: Representa una adopción aprobada y en curso, relacionando mascota, adoptante y veterinario.

**Atributos**:
- `idAdopcion`: Identificador único de la adopción
- `idMascota`: Mascota adoptada
- `idAdoptante`: Adoptante responsable
- `idVeterinario`: Veterinario asignado
- `fechaAdopcion`: Fecha de adopción
- `estado`: En prueba, confirmada, devuelta
- `tienePeriodoPrueba`: Indica si tiene período de prueba

**Métodos**:
- `finalizarAdopcion()`: Confirmar adopción definitiva
- `marcarComoDevuelta()`: Marcar como devuelta
- `asignarVeterinario(veterinario)`: Asignar veterinario
- `obtenerHistorial()`: Obtener historial completo

---

#### ConvivenciaPrueba

**Responsabilidad**: Gestiona el período de prueba opcional antes de confirmar definitivamente la adopción.

**Atributos**:
- `idPrueba`: Identificador único de la prueba
- `idAdopcion`: Adopción asociada
- `fechaInicio`: Inicio del período
- `fechaFin`: Fin del período
- `duracionDias`: Duración en días
- `resultado`: Exitosa, fallida, en curso
- `observaciones`: Notas sobre la convivencia

**Métodos**:
- `iniciarPrueba()`: Comenzar período de prueba
- `finalizarPrueba(resultado)`: Terminar con resultado
- `extenderPrueba(dias)`: Extender duración
- `evaluarCompatibilidad()`: Evaluar adaptación
- `registrarObservacion(nota)`: Añadir observación

---

#### SeguimientoAdopcion

**Responsabilidad**: Gestiona el seguimiento post-adopción realizado por el veterinario asignado.

**Atributos**:
- `idSeguimiento`: Identificador único del seguimiento
- `idAdopcion`: Adopción que se monitorea
- `frecuencia`: Frecuencia de revisiones
- `notas`: Array de observaciones
- `proximaRevision`: Fecha próxima revisión

**Métodos**:
- `agendarRevision()`: Programar próxima revisión
- `registrarObservacion(nota)`: Registrar observación
- `actualizarFrecuencia(frecuencia)`: Cambiar frecuencia
- `notificarProximaRevision()`: Enviar recordatorio

---

#### Devolución

**Responsabilidad**: Procesa las devoluciones de mascotas al refugio.

**Atributos**:
- `idDevolucion`: Identificador único de la devolución
- `idAdopcion`: Adopción que se cancela
- `idMascota`: Mascota devuelta
- `fechaDevolucion`: Fecha de devolución
- `motivo`: Razón de la devolución
- `descripcionDetallada`: Descripción completa
- `estadoMascota`: Estado de salud al regresar

**Métodos**:
- `procesarDevolucion()`: Procesar devolución
- `actualizarEstadoMascota()`: Actualizar estado
- `notificarRefugio()`: Notificar al refugio
- `agregarAlHistorial()`: Registrar en historial

---

#### HistorialAdopcion

**Responsabilidad**: Mantiene un registro cronológico completo de adopciones y devoluciones de cada mascota.

**Atributos**:
- `idHistorial`: Identificador único del historial
- `idMascota`: Mascota asociada
- `tipo`: Adopción o devolución
- `fecha`: Fecha del evento
- `motivo`: Razón del evento
- `detalles`: Información adicional

**Métodos**:
- `registrarEventoHistorial()`: Registrar nuevo evento
- `obtenerHistorialCompleto()`: Obtener historial completo
- `filtrarPorTipo(tipo)`: Filtrar por tipo de evento

---

### 3.4. Gestión Médica

#### EventoMedico

**Responsabilidad**: Registra eventos médicos significativos (accidentes, enfermedades, cirugías).

**Atributos**:
- `idEvento`: Identificador único del evento
- `idMascota`: Mascota afectada
- `tipoEvento`: Accidente, enfermedad, cirugía, etc.
- `fechaEvento`: Fecha del evento
- `descripcion`: Descripción del evento
- `diagnostico`: Diagnóstico médico
- `tratamiento`: Tratamiento aplicado
- `idVeterinario`: Veterinario que atendió
- `adjuntos`: Array de documentos adjuntos

**Métodos**:
- `registrarEvento()`: Crear nuevo evento
- `actualizarEvento()`: Modificar evento existente
- `eliminarEvento()`: Eliminar registro
- `adjuntarDocumento(documento)`: Adjuntar documento

---

#### RegistroVacunacion

**Responsabilidad**: Contenedor del historial completo de vacunación de una mascota.

**Atributos**:
- `idRegistro`: Identificador único del registro
- `idMascota`: Mascota asociada

**Métodos**:
- `agregarVacuna(vacuna)`: Añadir nueva vacuna
- `obtenerProximasVacunas()`: Listar vacunas pendientes
- `generarCalendarioVacunacion()`: Crear calendario
- `verificarVacunasVencidas()`: Verificar vencimientos

---

#### Vacuna

**Responsabilidad**: Representa una vacuna específica aplicada a una mascota.

**Atributos**:
- `idVacuna`: Identificador único de la vacuna
- `nombreVacuna`: Nombre de la vacuna
- `fechaAplicacion`: Fecha de aplicación
- `proximaFecha`: Fecha próxima dosis
- `idVeterinario`: Veterinario que aplicó
- `numeroLote`: Lote de la vacuna
- `observaciones`: Notas adicionales

**Métodos**:
- `estaVencida()`: Verificar si está vencida
- `calcularProximaFecha()`: Calcular próxima dosis
- `enviarRecordatorio()`: Enviar recordatorio

---

### 3.5. Sistema de Comunicación

#### Mensaje

**Responsabilidad**: Facilita la comunicación directa entre usuarios del sistema (adoptantes, refugios, veterinarios).

**Atributos**:
- `idMensaje`: Identificador único del mensaje
- `idRemitente`: Usuario que envía
- `tipoRemitente`: Tipo de usuario remitente
- `idDestinatario`: Usuario que recibe
- `tipoDestinatario`: Tipo de usuario destinatario
- `marcaTiempo`: Fecha y hora de envío
- `asunto`: Asunto del mensaje
- `contenido`: Contenido del mensaje
- `leido`: Indica si fue leído

**Métodos**:
- `enviarMensaje()`: Enviar mensaje
- `marcarComoLeido()`: Marcar como leído
- `eliminarMensaje()`: Eliminar mensaje
- `responder()`: Responder mensaje

---

#### Notificación

**Responsabilidad**: Envía notificaciones automáticas sobre eventos importantes (citas, vacunaciones, recordatorios).

**Atributos**:
- `idNotificacion`: Identificador único de la notificación
- `idUsuario`: Usuario que recibe
- `tipoUsuario`: Tipo de usuario
- `tipoNotificacion`: Tipo de notificación
- `mensaje`: Contenido de la notificación
- `marcaTiempo`: Fecha y hora
- `leida`: Indica si fue leída
- `entidadRelacionada`: Entidad relacionada

**Métodos**:
- `crearNotificacion()`: Crear notificación
- `enviarNotificacion()`: Enviar notificación
- `marcarComoLeida()`: Marcar como leída
- `eliminarNotificacion()`: Eliminar notificación

---

### 3.6. Funcionalidades Adicionales

#### EventoRefugio

**Responsabilidad**: Gestiona eventos organizados por el refugio (ferias de adopción, talleres, campañas de vacunación).

**Atributos**:
- `idEvento`: Identificador único del evento
- `idRefugio`: Refugio organizador
- `tipoEvento`: Feria, taller, campaña
- `titulo`: Título del evento
- `descripcion`: Descripción del evento
- `fechaEvento`: Fecha del evento
- `ubicacion`: Lugar del evento
- `capacidadMaxima`: Cupo máximo
- `cantidadRegistrados`: Inscritos actuales

**Métodos**:
- `crearEvento()`: Crear nuevo evento
- `actualizarEvento()`: Modificar evento
- `cancelarEvento()`: Cancelar evento
- `registrarAsistente()`: Registrar participante
- `enviarRecordatorios()`: Enviar recordatorios

---

#### Reseña

**Responsabilidad**: Permite a los adoptantes calificar y comentar sobre mascotas adoptadas.

**Atributos**:
- `idReseña`: Identificador único de la reseña
- `idMascota`: Mascota reseñada
- `idAdoptante`: Adoptante que escribe
- `calificacion`: Calificación numérica
- `comentario`: Comentario escrito
- `fechaReseña`: Fecha de publicación
- `fotos`: Array de fotografías

**Métodos**:
- `escribirReseña()`: Crear reseña
- `actualizarReseña()`: Modificar reseña
- `eliminarReseña()`: Eliminar reseña
- `agregarFoto(foto)`: Añadir fotografía

---

#### Reporte

**Responsabilidad**: Genera estadísticas y reportes para la administración del refugio.

**Atributos**:
- `idReporte`: Identificador único del reporte
- `idRefugio`: Refugio solicitante
- `tipoReporte`: Tipo de reporte
- `fechaInicio`: Fecha inicio período
- `fechaFin`: Fecha fin período
- `datos`: Datos del reporte
- `fechaGeneracion`: Fecha de generación

**Métodos**:
- `generarEstadisticasAdopcion()`: Estadísticas de adopciones
- `generarEstadisticasDevoluciones()`: Estadísticas de devoluciones
- `generarEstadisticasMedicas()`: Estadísticas médicas
- `exportarAPDF()`: Exportar a PDF
- `exportarAExcel()`: Exportar a Excel

---

## 4. Relaciones Principales

### Relaciones de Herencia

- **Adoptante** hereda de **Usuario**
- **Veterinario** hereda de **Usuario**

### Relaciones de Composición

- **Mascota** tiene **RegistroVacunacion** (1:1)
- **RegistroVacunacion** contiene múltiples **Vacunas** (1:N)
- **Mascota** tiene **HistorialAdopcion** (1:1)

### Flujo del Proceso de Adopción

1. **SolicitudAdopcion** se convierte en **Adopción** (1:0..1)
2. **Adopción** puede tener **ConvivenciaPrueba** (1:0..1)
3. **Adopción** requiere **SeguimientoAdopcion** (1:1)
4. **Adopción** puede resultar en **Devolución** (1:0..1)

### Relaciones de Gestión

- **Refugio** gestiona **Mascotas** (1:N)
- **Refugio** emplea **Veterinarios** (1:N)
- **Veterinario** monitorea **Adopciones** (1:N)
- **Adoptante** puede tener múltiples **Adopciones** (1:N)
- **Mascota** participa en múltiples **Adopciones** (1:N)

### Relaciones Médicas

- **Mascota** tiene múltiples **EventosMedicos** (1:N)
- **Veterinario** registra múltiples **EventosMedicos** (1:N)
- **Veterinario** aplica múltiples **Vacunas** (1:N)

### Relaciones de Comunicación

- **Usuario** (Adoptante/Veterinario) envía/recibe **Mensajes** (N:N)
- **Usuario** recibe **Notificaciones** (1:N)
- **Refugio** envía/recibe **Mensajes** (1:N)

### Relaciones de Historial

- **HistorialAdopcion** registra múltiples **Adopciones** (1:N)
- **HistorialAdopcion** registra múltiples **Devoluciones** (1:N)
- **Devolución** devuelve una **Mascota** (1:1)
- **Devolución** cancela una **Adopción** (1:1)

### Relaciones Adicionales

- **Refugio** organiza múltiples **EventosRefugio** (1:N)
- **Adoptante** escribe múltiples **Reseñas** (1:N)
- **Mascota** recibe múltiples **Reseñas** (1:N)
- **Refugio** genera múltiples **Reportes** (1:N)

---

## 5. Ventajas del Diseño Unificado

### Escalabilidad
La arquitectura permite agregar nuevos tipos de usuarios heredando de Usuario sin modificar el código existente.

### Trazabilidad
HistorialAdopcion y SeguimientoAdopcion proporcionan auditoría completa de todas las operaciones.

### Flexibilidad
El proceso de adopción es configurable con período de prueba opcional, adaptándose a diferentes políticas de refugios.

### Reutilización
La herencia de Usuario evita duplicación de código para funcionalidades comunes como login y gestión de perfil.

### Mantenibilidad
Separación clara de responsabilidades facilita el mantenimiento y la evolución del sistema.

### Robustez
El flujo SolicitudAdopcion → Adopción → ConvivenciaPrueba → SeguimientoAdopcion garantiza un proceso controlado.

### Extensibilidad
Fácil agregar nuevas funcionalidades como notificaciones push, integración con sistemas de pago, o módulos de voluntariado.

---

## 6. Resumen de Clases

| # | Clase | Tipo | Propósito Principal |
|---|-------|------|---------------------|
| 1 | Usuario | Abstracta | Clase base para usuarios del sistema |
| 2 | Adoptante | Concreta | Personas que adoptan mascotas |
| 3 | Veterinario | Concreta | Profesionales veterinarios |
| 4 | Mascota | Concreta | Mascotas disponibles o adoptadas |
| 5 | Refugio | Concreta | Administración de refugios |
| 6 | SolicitudAdopcion | Concreta | Solicitudes de adopción |
| 7 | Adopción | Concreta | Adopciones aprobadas |
| 8 | ConvivenciaPrueba | Concreta | Períodos de prueba |
| 9 | SeguimientoAdopcion | Concreta | Seguimiento post-adopción |
| 10 | Devolución | Concreta | Devoluciones de mascotas |
| 11 | HistorialAdopcion | Concreta | Historial completo |
| 12 | EventoMedico | Concreta | Eventos médicos |
| 13 | RegistroVacunacion | Concreta | Historial de vacunas |
| 14 | Vacuna | Concreta | Vacunas individuales |
| 15 | Mensaje | Concreta | Mensajería directa |
| 16 | Notificación | Concreta | Notificaciones automáticas |
| 17 | EventoRefugio | Concreta | Eventos organizados |
| 18 | Reseña | Concreta | Reseñas de adoptantes |
| 19 | Reporte | Concreta | Reportes estadísticos |

**Total: 19 clases** (1 abstracta, 18 concretas)

---

## 7. UML Grupal.

[![](https://mermaid.ink/img/pako:eNqtWt1u28oRfhWCwAGU458TyU7jCGkAHUtOBNiWIcm-aH0uVuRI3oDiqktScJP6AXrd5-jFeQa_WGeXS5ErDn-UVBc2xdnZn2_-Z_Xd9YQPbt_1AhZFQ85Wkq0fQwc_v_zi_JX4OJfXg9nI-V39uZ_dD6bjCTkunST9qyd37qOESS6c7-lL9fn4kS2iWDIv_vQpf3vCw9jhvhlfeI9DebhyQrFeSCi_hzXjQfl1DAEsRViY6IiH3ONMziDiIuy8KVA8kJIk4B4TFvBvTN6BXPIgI74UD1qL2cz5MpqOhoPhYOYMDwVv4ItNzMIYivAZoHa08tnZBoKA-wSIPpfgeXhKAjC-EQ98yyH0WYG6ECJAGoTwhX8VEUmZoDCjGxZ5ImZRaea__-FsJCxBQojwF-hHkQhQIjGT6ixqV511OsmbstQuRbjlWz3FnUxgwaixngiXXK7rJ_RhK4ItSLNhakgu9nG4FDUDffjK5BQieP1zn_5SFucDxICI7NuDEWiBeoBIEV2INoCwIJn5EFFCjzYi5AuuR5TWncIyWRXXPJKw4spA5QgBj8UN-NwT2fGOHdBvLbw2KEgmH5iXhCwfuNXf31gzp7DOYJXwNVfzdJiRFS2AaboXkc5dJVO2UmqLg7dc2zA1Zy7yaBDxVch8Fh1uz87NYHY5mQ9aWrBZkRC3oRzg6LSYCYJk39je9GAL2gyM4JlQrZit2eufFAHWG8DIoKREbBM89Jda5UZGAYE0_qWIBaGVTyhWITm7DmDFLJfjM3R4S_CeCNoOi5hZxlClyrkijTRLJ-W0dQf1fU_XCRVPR13hYTrqREWaWMToBeUXc6Ig8z4QdeqGmbUOV8Hp6Or-c-sgYkAhVLAEV5MKejwhFasurJTicH3grlQYJGy5D5QqoQp6km_sDeRerJWjT-N7zdAVag4ugL4rjVqJvwsyUfbGmlr7GFnw6qRXWimVUJ5rI2QMHRWFLZ2RKxZq9dUaaStmK5W5m04uR7OJSj4Gw8nd5fj1P7ctNad0UkKHdmNaOLjqxCU3eWq-KqM379ci5ltGqh8qjS-8RLuwyApYUiyY7NixCZdHpDt6PksKu0QFz6QyAosPtixIVIKy3rA4i7Kd6iygBsyM9FNY1mUTOc7EUlUw54keGgkXvkgTsAIES1xIW9HOJIoAYT7maXzEELYJBGhfDYayzZ_rHGgNyKV0kUB7_xjVQshhG6tslEb0iu_LzU-kVsshJ9JiR0KUBLRGi0UEMlXpYkzNcmGTAL-hJGBou8ktTX1G_HzIxvi4rdaKbLvUSb7BTlib8xYyvTovko9qIw8D0xJNNtEypgw_3KtGtKTQ7p_5mmWJYk0Keci592LJ1W5fnXyLxaHIypcqY76zt1Oj0ENVtSQV8OXEn3EpuSqT8xW9ragNwkOIWRDUJG6ltY9QLphOMpmvXFGHj4oTdEhQTVrTIdK3QdDGeZQSOQLy3Zj2ib2K7STch4CskLV8wl6xVjof6TmVjQcQiz0fEqh57oSc406LqUirROPzaDbXycXN67-H48u2FVIx7yZwTsmHgVziyaEukepSyDy9ZatQYPrnUVWSZFhB0a6rrqRHD8X8r8leYrInzSojKBMhQP8Z0nx6GbStLBPq7HKiahso191kAZEOahZPZoCmRVDuDBgNNQ4xSsfZ9ZNJlS-x0FSemhd7AnuFfuoIzCQPyv9WFfumM6NHUk0ZTaiqkErUQn6lWyJUHmFC0NWe5bdoAoUoNCmuBdXzq0oZlMM1ANgtTxZ4SbCLQHo3tkJhAqV8qSckbltIfmClOrm5v0UvcEi9cQNhxL5SzU5DIRRwzVFvKECUI6DIWcREcw7RckmgFW_FCC1CndHOOaw3VKsuSkgX4wncSMjLqXUA1kuDvDlyRSZ9rXhIB0DxYTa4ESrzqzGBWxM-K0y9SG7ftFdA1hIrps3CYEnsNfDvsKTSjjBWyewUAr2SlZoceRKYLG6EsINKsi0SRoqEYj7kBmGA4XQ8uR1c4_MhQbW681MRVSsbQmRU3dHiJGgdUptDcbKg1cxjG6bcGAYX5bFK1EzEaQD1rbCqRXxoSMUpPVQYirQL04MI_ysP0-A764KPuT8g46um_HQ7AJ19jZV5QuUClZ2C8iaqOnVHWuILvrsRqWrpl6mZqZCcdOuVRFJ30UgkNeUwjS8z_UAjILMGZjc18-GfdVqz17w0uY6udrjKPFlE9laIcXkJBVHTWJ1276VZ8KxOjap9N7yiCaNntIuDHNl0dD1QLmykL0HVjejt5bi5Qsgujz_-6-SkcBnad55AQubDrUHFKzZ7WOsNtu2uZ9710e0-us7JySd8ent6-it-yW59-k7WNW5ksTcOqjxrZrLdfN_JusWNjJmhqA0qpWhkKLeC-44Ejy_gQHTbXp9lEFae2lSM_bQzWc3U1cctFTONfC0PXsNa4NgwifbGNwwzkUa-LB40L6Seys0K62itBaMuB-aD2_moUTS5IbbES0XfFqwWwjpUtGDKwUqDD7TgyeoM5Am3r_9lvxVxruW0kuQftIAfupApw7q3u64NYASq3thyUFae6Vwdb7lhjlqbgA-OrstrJlBPVJdXwfOPBHcAJWazprWBQoMzW9k0sWX9AbqWw-WhnkayBo5iNGnLY_vo9N7CF86hAeZhNB9Nx7etfgdUXLLeZNYi5OgIMktrYNzzoVk-24rXNEsQAd3jaMVTpSAFM2-Y4f9heqYzOWsR20sBow4IVdrnLtfCljA1W43krmBxMCYfeKAv49l8Mh0PrhtPVDCvauPx9f3cFhpZis49rZJSlnIwavLzRb1rxW35CZu_NWy3k_n4qnVzytK83T5yMLIEtO9kVxAOc4_dleS-21-yIIJjdw1yzdR3V9cmj278BGt4dPv46MOSoZ97dB_DF-TbsPBvQqzdfox--NiVIlk9ZV-SjaobzC82dyP0pd6lSMLY7ffO9Qxu_7v77PZPum_PT8_Pe-cfer3zXvfs_cVfjt1_4vveWe_0_H33ffdDt_v-7Kx38XLsftOr9k7fnr17d3Zx9vbi3YfeRe_83bGLqoyCuTE_GlX_Xv4HrtG3KQ?type=png)](https://mermaid.live/edit#pako:eNqtWt1u28oRfhWCwAGU458TyU7jCGkAHUtOBNiWIcm-aH0uVuRI3oDiqktScJP6AXrd5-jFeQa_WGeXS5ErDn-UVBc2xdnZn2_-Z_Xd9YQPbt_1AhZFQ85Wkq0fQwc_v_zi_JX4OJfXg9nI-V39uZ_dD6bjCTkunST9qyd37qOESS6c7-lL9fn4kS2iWDIv_vQpf3vCw9jhvhlfeI9DebhyQrFeSCi_hzXjQfl1DAEsRViY6IiH3ONMziDiIuy8KVA8kJIk4B4TFvBvTN6BXPIgI74UD1qL2cz5MpqOhoPhYOYMDwVv4ItNzMIYivAZoHa08tnZBoKA-wSIPpfgeXhKAjC-EQ98yyH0WYG6ECJAGoTwhX8VEUmZoDCjGxZ5ImZRaea__-FsJCxBQojwF-hHkQhQIjGT6ixqV511OsmbstQuRbjlWz3FnUxgwaixngiXXK7rJ_RhK4ItSLNhakgu9nG4FDUDffjK5BQieP1zn_5SFucDxICI7NuDEWiBeoBIEV2INoCwIJn5EFFCjzYi5AuuR5TWncIyWRXXPJKw4spA5QgBj8UN-NwT2fGOHdBvLbw2KEgmH5iXhCwfuNXf31gzp7DOYJXwNVfzdJiRFS2AaboXkc5dJVO2UmqLg7dc2zA1Zy7yaBDxVch8Fh1uz87NYHY5mQ9aWrBZkRC3oRzg6LSYCYJk39je9GAL2gyM4JlQrZit2eufFAHWG8DIoKREbBM89Jda5UZGAYE0_qWIBaGVTyhWITm7DmDFLJfjM3R4S_CeCNoOi5hZxlClyrkijTRLJ-W0dQf1fU_XCRVPR13hYTrqREWaWMToBeUXc6Ig8z4QdeqGmbUOV8Hp6Or-c-sgYkAhVLAEV5MKejwhFasurJTicH3grlQYJGy5D5QqoQp6km_sDeRerJWjT-N7zdAVag4ugL4rjVqJvwsyUfbGmlr7GFnw6qRXWimVUJ5rI2QMHRWFLZ2RKxZq9dUaaStmK5W5m04uR7OJSj4Gw8nd5fj1P7ctNad0UkKHdmNaOLjqxCU3eWq-KqM379ci5ltGqh8qjS-8RLuwyApYUiyY7NixCZdHpDt6PksKu0QFz6QyAosPtixIVIKy3rA4i7Kd6iygBsyM9FNY1mUTOc7EUlUw54keGgkXvkgTsAIES1xIW9HOJIoAYT7maXzEELYJBGhfDYayzZ_rHGgNyKV0kUB7_xjVQshhG6tslEb0iu_LzU-kVsshJ9JiR0KUBLRGi0UEMlXpYkzNcmGTAL-hJGBou8ktTX1G_HzIxvi4rdaKbLvUSb7BTlib8xYyvTovko9qIw8D0xJNNtEypgw_3KtGtKTQ7p_5mmWJYk0Keci592LJ1W5fnXyLxaHIypcqY76zt1Oj0ENVtSQV8OXEn3EpuSqT8xW9ragNwkOIWRDUJG6ltY9QLphOMpmvXFGHj4oTdEhQTVrTIdK3QdDGeZQSOQLy3Zj2ib2K7STch4CskLV8wl6xVjof6TmVjQcQiz0fEqh57oSc406LqUirROPzaDbXycXN67-H48u2FVIx7yZwTsmHgVziyaEukepSyDy9ZatQYPrnUVWSZFhB0a6rrqRHD8X8r8leYrInzSojKBMhQP8Z0nx6GbStLBPq7HKiahso191kAZEOahZPZoCmRVDuDBgNNQ4xSsfZ9ZNJlS-x0FSemhd7AnuFfuoIzCQPyv9WFfumM6NHUk0ZTaiqkErUQn6lWyJUHmFC0NWe5bdoAoUoNCmuBdXzq0oZlMM1ANgtTxZ4SbCLQHo3tkJhAqV8qSckbltIfmClOrm5v0UvcEi9cQNhxL5SzU5DIRRwzVFvKECUI6DIWcREcw7RckmgFW_FCC1CndHOOaw3VKsuSkgX4wncSMjLqXUA1kuDvDlyRSZ9rXhIB0DxYTa4ESrzqzGBWxM-K0y9SG7ftFdA1hIrps3CYEnsNfDvsKTSjjBWyewUAr2SlZoceRKYLG6EsINKsi0SRoqEYj7kBmGA4XQ8uR1c4_MhQbW681MRVSsbQmRU3dHiJGgdUptDcbKg1cxjG6bcGAYX5bFK1EzEaQD1rbCqRXxoSMUpPVQYirQL04MI_ysP0-A764KPuT8g46um_HQ7AJ19jZV5QuUClZ2C8iaqOnVHWuILvrsRqWrpl6mZqZCcdOuVRFJ30UgkNeUwjS8z_UAjILMGZjc18-GfdVqz17w0uY6udrjKPFlE9laIcXkJBVHTWJ1276VZ8KxOjap9N7yiCaNntIuDHNl0dD1QLmykL0HVjejt5bi5Qsgujz_-6-SkcBnad55AQubDrUHFKzZ7WOsNtu2uZ9710e0-us7JySd8ent6-it-yW59-k7WNW5ksTcOqjxrZrLdfN_JusWNjJmhqA0qpWhkKLeC-44Ejy_gQHTbXp9lEFae2lSM_bQzWc3U1cctFTONfC0PXsNa4NgwifbGNwwzkUa-LB40L6Seys0K62itBaMuB-aD2_moUTS5IbbES0XfFqwWwjpUtGDKwUqDD7TgyeoM5Am3r_9lvxVxruW0kuQftIAfupApw7q3u64NYASq3thyUFae6Vwdb7lhjlqbgA-OrstrJlBPVJdXwfOPBHcAJWazprWBQoMzW9k0sWX9AbqWw-WhnkayBo5iNGnLY_vo9N7CF86hAeZhNB9Nx7etfgdUXLLeZNYi5OgIMktrYNzzoVk-24rXNEsQAd3jaMVTpSAFM2-Y4f9heqYzOWsR20sBow4IVdrnLtfCljA1W43krmBxMCYfeKAv49l8Mh0PrhtPVDCvauPx9f3cFhpZis49rZJSlnIwavLzRb1rxW35CZu_NWy3k_n4qnVzytK83T5yMLIEtO9kVxAOc4_dleS-21-yIIJjdw1yzdR3V9cmj278BGt4dPv46MOSoZ97dB_DF-TbsPBvQqzdfox--NiVIlk9ZV-SjaobzC82dyP0pd6lSMLY7ffO9Qxu_7v77PZPum_PT8_Pe-cfer3zXvfs_cVfjt1_4vveWe_0_H33ffdDt_v-7Kx38XLsftOr9k7fnr17d3Zx9vbi3YfeRe_83bGLqoyCuTE_GlX_Xv4HrtG3KQ)