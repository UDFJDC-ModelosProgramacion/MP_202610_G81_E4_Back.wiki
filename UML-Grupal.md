<html>
<body>
<!--StartFragment--><html><head></head><body><h1>DIAGRAMA UML UNIFICADO - SISTEMA DE ADOPCIÓN DE MASCOTAS</h1>
<h2>1. Introducción</h2>
<p>Este diagrama UML unificado combina las mejores características de múltiples diseños para proporcionar una arquitectura completa y robusta del sistema de adopción de mascotas. El diagrama implementa principios de diseño orientado a objetos incluyendo herencia, encapsulación y relaciones bien definidas entre clases.</p>
<h2>2. Mejoras del Diagrama Unificado</h2>
<p>El diagrama unificado incorpora las siguientes mejoras arquitectónicas:</p>
<ul>
<li>
<p><strong>Jerarquía de Herencia</strong>: Implementa una clase abstracta Usuario de la cual heredan Adoptante y Veterinario, promoviendo la reutilización de código y un diseño más limpio.</p>
</li>
<li>
<p><strong>Proceso de Adopción Completo</strong>: Incluye SolicitudAdopcion como paso previo a la adopción, permitiendo un flujo más realista del proceso.</p>
</li>
<li>
<p><strong>Seguimiento Estructurado</strong>: Añade la clase SeguimientoAdopcion para gestionar revisiones periódicas post-adopción de manera organizada.</p>
</li>
<li>
<p><strong>Gestión de Vacunas Mejorada</strong>: Separa Vacuna como clase independiente dentro de RegistroVacunacion, permitiendo mejor control y trazabilidad.</p>
</li>
<li>
<p><strong>Historial Centralizado</strong>: Implementa HistorialAdopcion como clase dedicada para mantener un registro completo de adopciones y devoluciones.</p>
</li>
</ul>
<h2>3. Arquitectura de Clases</h2>
<h3>3.1. Jerarquía de Usuario</h3>
<h4>Usuario (Clase Abstracta)</h4>
<p><strong>Responsabilidad</strong>: Clase base abstracta que define los atributos y comportamientos comunes para todos los tipos de usuarios del sistema.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idUsuario</code>: Identificador único del usuario</li>
<li><code>nombre</code>: Nombre del usuario</li>
<li><code>email</code>: Correo electrónico</li>
<li><code>telefono</code>: Número de contacto</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>iniciarSesion()</code>: Autenticación en el sistema</li>
<li><code>cerrarSesion()</code>: Cierre de sesión</li>
<li><code>actualizarPerfil()</code>: Actualización de datos personales</li>
</ul>
<hr>
<h4>Adoptante</h4>
<p><strong>Hereda de</strong>: Usuario</p>
<p><strong>Responsabilidad</strong>: Representa a las personas interesadas en adoptar mascotas y gestiona sus adopciones.</p>
<p><strong>Atributos adicionales</strong>:</p>
<ul>
<li><code>idAdoptante</code>: Identificador único del adoptante</li>
<li><code>apellido</code>: Apellido del adoptante</li>
<li><code>direccion</code>: Dirección de residencia</li>
<li><code>tipoVivienda</code>: Casa o apartamento</li>
<li><code>tieneHijos</code>: Indica si tiene hijos</li>
<li><code>tieneOtrasMascotas</code>: Indica si tiene otras mascotas</li>
<li><code>preferencias</code>: Array con preferencias de adopción</li>
</ul>
<p><strong>Métodos específicos</strong>:</p>
<ul>
<li><code>solicitarAdopcion(mascota)</code>: Crear solicitud de adopción</li>
<li><code>iniciarConvivenciaPrueba(mascota)</code>: Iniciar período de prueba</li>
<li><code>confirmarAdopcion(mascota)</code>: Confirmar adopción definitiva</li>
<li><code>devolverMascota(mascota)</code>: Devolver mascota al refugio</li>
<li><code>actualizarInfoMascota(mascota)</code>: Actualizar información post-adopción</li>
<li><code>dejarReseña(mascota)</code>: Escribir reseña de la mascota</li>
</ul>
<hr>
<h4>Veterinario</h4>
<p><strong>Hereda de</strong>: Usuario</p>
<p><strong>Responsabilidad</strong>: Representa a los veterinarios asociados a los refugios, encargados del seguimiento médico post-adopción.</p>
<p><strong>Atributos adicionales</strong>:</p>
<ul>
<li><code>idVeterinario</code>: Identificador único del veterinario</li>
<li><code>apellido</code>: Apellido del veterinario</li>
<li><code>especialidades</code>: Array con áreas de especialización</li>
<li><code>disponibilidad</code>: Horarios disponibles</li>
<li><code>idRefugio</code>: Refugio al que pertenece</li>
</ul>
<p><strong>Métodos específicos</strong>:</p>
<ul>
<li><code>registrarEventoMedico(mascota, evento)</code>: Registrar evento médico</li>
<li><code>aplicarVacuna(mascota, vacuna)</code>: Administrar vacuna</li>
<li><code>realizarSeguimiento(adopcion)</code>: Realizar seguimiento post-adopción</li>
<li><code>actualizarRegistroVacunacion(mascota)</code>: Actualizar historial de vacunas</li>
<li><code>agendarRevision(adopcion)</code>: Programar revisión</li>
<li><code>verMascotasAsignadas()</code>: Ver mascotas bajo su cuidado</li>
</ul>
<hr>
<h3>3.2. Clases Core del Sistema</h3>
<h4>Mascota</h4>
<p><strong>Responsabilidad</strong>: Gestiona toda la información relacionada con cada mascota del sistema.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idMascota</code>: Identificador único de la mascota</li>
<li><code>nombre</code>: Nombre de la mascota</li>
<li><code>especie</code>: Perro, gato, etc.</li>
<li><code>raza</code>: Raza específica</li>
<li><code>edad</code>: Edad en años</li>
<li><code>sexo</code>: Macho o hembra</li>
<li><code>tamaño</code>: Pequeño, mediano, grande</li>
<li><code>temperamento</code>: Descripción del comportamiento</li>
<li><code>necesidadesEspeciales</code>: Cuidados especiales requeridos</li>
<li><code>fotos</code>: Array de fotografías</li>
<li><code>historiaLlegada</code>: Cómo llegó al refugio</li>
<li><code>fechaLlegada</code>: Fecha de ingreso al refugio</li>
<li><code>estado</code>: Disponible, en adopción, adoptado</li>
<li><code>idRefugio</code>: Refugio donde se encuentra</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>actualizarEstado(estado)</code>: Cambiar estado de disponibilidad</li>
<li><code>agregarEventoMedico(evento)</code>: Registrar evento médico</li>
<li><code>agregarFoto(foto)</code>: Añadir fotografía</li>
<li><code>obtenerHistorialAdopciones()</code>: Obtener historial completo</li>
<li><code>obtenerHistorialMedico()</code>: Obtener registros médicos</li>
</ul>
<hr>
<h4>Refugio</h4>
<p><strong>Responsabilidad</strong>: Administra el refugio y coordina todas sus operaciones.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idRefugio</code>: Identificador único del refugio</li>
<li><code>nombre</code>: Nombre del refugio</li>
<li><code>ciudad</code>: Ciudad donde se ubica</li>
<li><code>direccion</code>: Dirección física</li>
<li><code>telefono</code>: Teléfono de contacto</li>
<li><code>email</code>: Correo electrónico</li>
<li><code>fotos</code>: Array de fotografías del refugio</li>
<li><code>videos</code>: Array de videos del refugio</li>
<li><code>descripcion</code>: Descripción del refugio</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>registrarMascota(mascota)</code>: Dar de alta nueva mascota</li>
<li><code>actualizarPerfilMascota(mascota)</code>: Actualizar información</li>
<li><code>gestionarSolicitudAdopcion(solicitud)</code>: Procesar solicitud</li>
<li><code>asignarVeterinario(adopcion)</code>: Asignar veterinario a adopción</li>
<li><code>generarReporte(tipo)</code>: Generar reportes estadísticos</li>
<li><code>organizarEvento(evento)</code>: Crear eventos del refugio</li>
</ul>
<hr>
<h3>3.3. Proceso de Adopción</h3>
<h4>SolicitudAdopcion</h4>
<p><strong>Responsabilidad</strong>: Gestiona las solicitudes de adopción antes de que se concreten. Permite evaluación y aprobación.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idSolicitud</code>: Identificador único de la solicitud</li>
<li><code>idMascota</code>: Mascota solicitada</li>
<li><code>idAdoptante</code>: Adoptante que solicita</li>
<li><code>fechaSolicitud</code>: Fecha de la solicitud</li>
<li><code>estado</code>: Pendiente, aprobada, rechazada</li>
<li><code>motivacion</code>: Razones para adoptar</li>
<li><code>documentos</code>: Array de documentos adjuntos</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>aprobar()</code>: Aprobar la solicitud</li>
<li><code>rechazar(motivo)</code>: Rechazar con justificación</li>
<li><code>solicitarMasInfo()</code>: Pedir información adicional</li>
<li><code>evaluarCompatibilidad()</code>: Evaluar compatibilidad</li>
</ul>
<hr>
<h4>Adopción</h4>
<p><strong>Responsabilidad</strong>: Representa una adopción aprobada y en curso, relacionando mascota, adoptante y veterinario.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idAdopcion</code>: Identificador único de la adopción</li>
<li><code>idMascota</code>: Mascota adoptada</li>
<li><code>idAdoptante</code>: Adoptante responsable</li>
<li><code>idVeterinario</code>: Veterinario asignado</li>
<li><code>fechaAdopcion</code>: Fecha de adopción</li>
<li><code>estado</code>: En prueba, confirmada, devuelta</li>
<li><code>tienePeriodoPrueba</code>: Indica si tiene período de prueba</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>finalizarAdopcion()</code>: Confirmar adopción definitiva</li>
<li><code>marcarComoDevuelta()</code>: Marcar como devuelta</li>
<li><code>asignarVeterinario(veterinario)</code>: Asignar veterinario</li>
<li><code>obtenerHistorial()</code>: Obtener historial completo</li>
</ul>
<hr>
<h4>ConvivenciaPrueba</h4>
<p><strong>Responsabilidad</strong>: Gestiona el período de prueba opcional antes de confirmar definitivamente la adopción.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idPrueba</code>: Identificador único de la prueba</li>
<li><code>idAdopcion</code>: Adopción asociada</li>
<li><code>fechaInicio</code>: Inicio del período</li>
<li><code>fechaFin</code>: Fin del período</li>
<li><code>duracionDias</code>: Duración en días</li>
<li><code>resultado</code>: Exitosa, fallida, en curso</li>
<li><code>observaciones</code>: Notas sobre la convivencia</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>iniciarPrueba()</code>: Comenzar período de prueba</li>
<li><code>finalizarPrueba(resultado)</code>: Terminar con resultado</li>
<li><code>extenderPrueba(dias)</code>: Extender duración</li>
<li><code>evaluarCompatibilidad()</code>: Evaluar adaptación</li>
<li><code>registrarObservacion(nota)</code>: Añadir observación</li>
</ul>
<hr>
<h4>SeguimientoAdopcion</h4>
<p><strong>Responsabilidad</strong>: Gestiona el seguimiento post-adopción realizado por el veterinario asignado.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idSeguimiento</code>: Identificador único del seguimiento</li>
<li><code>idAdopcion</code>: Adopción que se monitorea</li>
<li><code>frecuencia</code>: Frecuencia de revisiones</li>
<li><code>notas</code>: Array de observaciones</li>
<li><code>proximaRevision</code>: Fecha próxima revisión</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>agendarRevision()</code>: Programar próxima revisión</li>
<li><code>registrarObservacion(nota)</code>: Registrar observación</li>
<li><code>actualizarFrecuencia(frecuencia)</code>: Cambiar frecuencia</li>
<li><code>notificarProximaRevision()</code>: Enviar recordatorio</li>
</ul>
<hr>
<h4>Devolución</h4>
<p><strong>Responsabilidad</strong>: Procesa las devoluciones de mascotas al refugio.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idDevolucion</code>: Identificador único de la devolución</li>
<li><code>idAdopcion</code>: Adopción que se cancela</li>
<li><code>idMascota</code>: Mascota devuelta</li>
<li><code>fechaDevolucion</code>: Fecha de devolución</li>
<li><code>motivo</code>: Razón de la devolución</li>
<li><code>descripcionDetallada</code>: Descripción completa</li>
<li><code>estadoMascota</code>: Estado de salud al regresar</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>procesarDevolucion()</code>: Procesar devolución</li>
<li><code>actualizarEstadoMascota()</code>: Actualizar estado</li>
<li><code>notificarRefugio()</code>: Notificar al refugio</li>
<li><code>agregarAlHistorial()</code>: Registrar en historial</li>
</ul>
<hr>
<h4>HistorialAdopcion</h4>
<p><strong>Responsabilidad</strong>: Mantiene un registro cronológico completo de adopciones y devoluciones de cada mascota.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idHistorial</code>: Identificador único del historial</li>
<li><code>idMascota</code>: Mascota asociada</li>
<li><code>tipo</code>: Adopción o devolución</li>
<li><code>fecha</code>: Fecha del evento</li>
<li><code>motivo</code>: Razón del evento</li>
<li><code>detalles</code>: Información adicional</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>registrarEventoHistorial()</code>: Registrar nuevo evento</li>
<li><code>obtenerHistorialCompleto()</code>: Obtener historial completo</li>
<li><code>filtrarPorTipo(tipo)</code>: Filtrar por tipo de evento</li>
</ul>
<hr>
<h3>3.4. Gestión Médica</h3>
<h4>EventoMedico</h4>
<p><strong>Responsabilidad</strong>: Registra eventos médicos significativos (accidentes, enfermedades, cirugías).</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idEvento</code>: Identificador único del evento</li>
<li><code>idMascota</code>: Mascota afectada</li>
<li><code>tipoEvento</code>: Accidente, enfermedad, cirugía, etc.</li>
<li><code>fechaEvento</code>: Fecha del evento</li>
<li><code>descripcion</code>: Descripción del evento</li>
<li><code>diagnostico</code>: Diagnóstico médico</li>
<li><code>tratamiento</code>: Tratamiento aplicado</li>
<li><code>idVeterinario</code>: Veterinario que atendió</li>
<li><code>adjuntos</code>: Array de documentos adjuntos</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>registrarEvento()</code>: Crear nuevo evento</li>
<li><code>actualizarEvento()</code>: Modificar evento existente</li>
<li><code>eliminarEvento()</code>: Eliminar registro</li>
<li><code>adjuntarDocumento(documento)</code>: Adjuntar documento</li>
</ul>
<hr>
<h4>RegistroVacunacion</h4>
<p><strong>Responsabilidad</strong>: Contenedor del historial completo de vacunación de una mascota.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idRegistro</code>: Identificador único del registro</li>
<li><code>idMascota</code>: Mascota asociada</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>agregarVacuna(vacuna)</code>: Añadir nueva vacuna</li>
<li><code>obtenerProximasVacunas()</code>: Listar vacunas pendientes</li>
<li><code>generarCalendarioVacunacion()</code>: Crear calendario</li>
<li><code>verificarVacunasVencidas()</code>: Verificar vencimientos</li>
</ul>
<hr>
<h4>Vacuna</h4>
<p><strong>Responsabilidad</strong>: Representa una vacuna específica aplicada a una mascota.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idVacuna</code>: Identificador único de la vacuna</li>
<li><code>nombreVacuna</code>: Nombre de la vacuna</li>
<li><code>fechaAplicacion</code>: Fecha de aplicación</li>
<li><code>proximaFecha</code>: Fecha próxima dosis</li>
<li><code>idVeterinario</code>: Veterinario que aplicó</li>
<li><code>numeroLote</code>: Lote de la vacuna</li>
<li><code>observaciones</code>: Notas adicionales</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>estaVencida()</code>: Verificar si está vencida</li>
<li><code>calcularProximaFecha()</code>: Calcular próxima dosis</li>
<li><code>enviarRecordatorio()</code>: Enviar recordatorio</li>
</ul>
<hr>
<h3>3.5. Sistema de Comunicación</h3>
<h4>Mensaje</h4>
<p><strong>Responsabilidad</strong>: Facilita la comunicación directa entre usuarios del sistema (adoptantes, refugios, veterinarios).</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idMensaje</code>: Identificador único del mensaje</li>
<li><code>idRemitente</code>: Usuario que envía</li>
<li><code>tipoRemitente</code>: Tipo de usuario remitente</li>
<li><code>idDestinatario</code>: Usuario que recibe</li>
<li><code>tipoDestinatario</code>: Tipo de usuario destinatario</li>
<li><code>marcaTiempo</code>: Fecha y hora de envío</li>
<li><code>asunto</code>: Asunto del mensaje</li>
<li><code>contenido</code>: Contenido del mensaje</li>
<li><code>leido</code>: Indica si fue leído</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>enviarMensaje()</code>: Enviar mensaje</li>
<li><code>marcarComoLeido()</code>: Marcar como leído</li>
<li><code>eliminarMensaje()</code>: Eliminar mensaje</li>
<li><code>responder()</code>: Responder mensaje</li>
</ul>
<hr>
<h4>Notificación</h4>
<p><strong>Responsabilidad</strong>: Envía notificaciones automáticas sobre eventos importantes (citas, vacunaciones, recordatorios).</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idNotificacion</code>: Identificador único de la notificación</li>
<li><code>idUsuario</code>: Usuario que recibe</li>
<li><code>tipoUsuario</code>: Tipo de usuario</li>
<li><code>tipoNotificacion</code>: Tipo de notificación</li>
<li><code>mensaje</code>: Contenido de la notificación</li>
<li><code>marcaTiempo</code>: Fecha y hora</li>
<li><code>leida</code>: Indica si fue leída</li>
<li><code>entidadRelacionada</code>: Entidad relacionada</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>crearNotificacion()</code>: Crear notificación</li>
<li><code>enviarNotificacion()</code>: Enviar notificación</li>
<li><code>marcarComoLeida()</code>: Marcar como leída</li>
<li><code>eliminarNotificacion()</code>: Eliminar notificación</li>
</ul>
<hr>
<h3>3.6. Funcionalidades Adicionales</h3>
<h4>EventoRefugio</h4>
<p><strong>Responsabilidad</strong>: Gestiona eventos organizados por el refugio (ferias de adopción, talleres, campañas de vacunación).</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idEvento</code>: Identificador único del evento</li>
<li><code>idRefugio</code>: Refugio organizador</li>
<li><code>tipoEvento</code>: Feria, taller, campaña</li>
<li><code>titulo</code>: Título del evento</li>
<li><code>descripcion</code>: Descripción del evento</li>
<li><code>fechaEvento</code>: Fecha del evento</li>
<li><code>ubicacion</code>: Lugar del evento</li>
<li><code>capacidadMaxima</code>: Cupo máximo</li>
<li><code>cantidadRegistrados</code>: Inscritos actuales</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>crearEvento()</code>: Crear nuevo evento</li>
<li><code>actualizarEvento()</code>: Modificar evento</li>
<li><code>cancelarEvento()</code>: Cancelar evento</li>
<li><code>registrarAsistente()</code>: Registrar participante</li>
<li><code>enviarRecordatorios()</code>: Enviar recordatorios</li>
</ul>
<hr>
<h4>Reseña</h4>
<p><strong>Responsabilidad</strong>: Permite a los adoptantes calificar y comentar sobre mascotas adoptadas.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idReseña</code>: Identificador único de la reseña</li>
<li><code>idMascota</code>: Mascota reseñada</li>
<li><code>idAdoptante</code>: Adoptante que escribe</li>
<li><code>calificacion</code>: Calificación numérica</li>
<li><code>comentario</code>: Comentario escrito</li>
<li><code>fechaReseña</code>: Fecha de publicación</li>
<li><code>fotos</code>: Array de fotografías</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>escribirReseña()</code>: Crear reseña</li>
<li><code>actualizarReseña()</code>: Modificar reseña</li>
<li><code>eliminarReseña()</code>: Eliminar reseña</li>
<li><code>agregarFoto(foto)</code>: Añadir fotografía</li>
</ul>
<hr>
<h4>Reporte</h4>
<p><strong>Responsabilidad</strong>: Genera estadísticas y reportes para la administración del refugio.</p>
<p><strong>Atributos</strong>:</p>
<ul>
<li><code>idReporte</code>: Identificador único del reporte</li>
<li><code>idRefugio</code>: Refugio solicitante</li>
<li><code>tipoReporte</code>: Tipo de reporte</li>
<li><code>fechaInicio</code>: Fecha inicio período</li>
<li><code>fechaFin</code>: Fecha fin período</li>
<li><code>datos</code>: Datos del reporte</li>
<li><code>fechaGeneracion</code>: Fecha de generación</li>
</ul>
<p><strong>Métodos</strong>:</p>
<ul>
<li><code>generarEstadisticasAdopcion()</code>: Estadísticas de adopciones</li>
<li><code>generarEstadisticasDevoluciones()</code>: Estadísticas de devoluciones</li>
<li><code>generarEstadisticasMedicas()</code>: Estadísticas médicas</li>
<li><code>exportarAPDF()</code>: Exportar a PDF</li>
<li><code>exportarAExcel()</code>: Exportar a Excel</li>
</ul>
<hr>
<h2>4. Relaciones Principales</h2>
<h3>Relaciones de Herencia</h3>
<ul>
<li><strong>Adoptante</strong> hereda de <strong>Usuario</strong></li>
<li><strong>Veterinario</strong> hereda de <strong>Usuario</strong></li>
</ul>
<h3>Relaciones de Composición</h3>
<ul>
<li><strong>Mascota</strong> tiene <strong>RegistroVacunacion</strong> (1:1)</li>
<li><strong>RegistroVacunacion</strong> contiene múltiples <strong>Vacunas</strong> (1:N)</li>
<li><strong>Mascota</strong> tiene <strong>HistorialAdopcion</strong> (1:1)</li>
</ul>
<h3>Flujo del Proceso de Adopción</h3>
<ol>
<li><strong>SolicitudAdopcion</strong> se convierte en <strong>Adopción</strong> (1:0..1)</li>
<li><strong>Adopción</strong> puede tener <strong>ConvivenciaPrueba</strong> (1:0..1)</li>
<li><strong>Adopción</strong> requiere <strong>SeguimientoAdopcion</strong> (1:1)</li>
<li><strong>Adopción</strong> puede resultar en <strong>Devolución</strong> (1:0..1)</li>
</ol>
<h3>Relaciones de Gestión</h3>
<ul>
<li><strong>Refugio</strong> gestiona <strong>Mascotas</strong> (1:N)</li>
<li><strong>Refugio</strong> emplea <strong>Veterinarios</strong> (1:N)</li>
<li><strong>Veterinario</strong> monitorea <strong>Adopciones</strong> (1:N)</li>
<li><strong>Adoptante</strong> puede tener múltiples <strong>Adopciones</strong> (1:N)</li>
<li><strong>Mascota</strong> participa en múltiples <strong>Adopciones</strong> (1:N)</li>
</ul>
<h3>Relaciones Médicas</h3>
<ul>
<li><strong>Mascota</strong> tiene múltiples <strong>EventosMedicos</strong> (1:N)</li>
<li><strong>Veterinario</strong> registra múltiples <strong>EventosMedicos</strong> (1:N)</li>
<li><strong>Veterinario</strong> aplica múltiples <strong>Vacunas</strong> (1:N)</li>
</ul>
<h3>Relaciones de Comunicación</h3>
<ul>
<li><strong>Usuario</strong> (Adoptante/Veterinario) envía/recibe <strong>Mensajes</strong> (N:N)</li>
<li><strong>Usuario</strong> recibe <strong>Notificaciones</strong> (1:N)</li>
<li><strong>Refugio</strong> envía/recibe <strong>Mensajes</strong> (1:N)</li>
</ul>
<h3>Relaciones de Historial</h3>
<ul>
<li><strong>HistorialAdopcion</strong> registra múltiples <strong>Adopciones</strong> (1:N)</li>
<li><strong>HistorialAdopcion</strong> registra múltiples <strong>Devoluciones</strong> (1:N)</li>
<li><strong>Devolución</strong> devuelve una <strong>Mascota</strong> (1:1)</li>
<li><strong>Devolución</strong> cancela una <strong>Adopción</strong> (1:1)</li>
</ul>
<h3>Relaciones Adicionales</h3>
<ul>
<li><strong>Refugio</strong> organiza múltiples <strong>EventosRefugio</strong> (1:N)</li>
<li><strong>Adoptante</strong> escribe múltiples <strong>Reseñas</strong> (1:N)</li>
<li><strong>Mascota</strong> recibe múltiples <strong>Reseñas</strong> (1:N)</li>
<li><strong>Refugio</strong> genera múltiples <strong>Reportes</strong> (1:N)</li>
</ul>
<hr>
<h2>5. Ventajas del Diseño Unificado</h2>
<h3>Escalabilidad</h3>
<p>La arquitectura permite agregar nuevos tipos de usuarios heredando de Usuario sin modificar el código existente.</p>
<h3>Trazabilidad</h3>
<p>HistorialAdopcion y SeguimientoAdopcion proporcionan auditoría completa de todas las operaciones.</p>
<h3>Flexibilidad</h3>
<p>El proceso de adopción es configurable con período de prueba opcional, adaptándose a diferentes políticas de refugios.</p>
<h3>Reutilización</h3>
<p>La herencia de Usuario evita duplicación de código para funcionalidades comunes como login y gestión de perfil.</p>
<h3>Mantenibilidad</h3>
<p>Separación clara de responsabilidades facilita el mantenimiento y la evolución del sistema.</p>
<h3>Robustez</h3>
<p>El flujo SolicitudAdopcion → Adopción → ConvivenciaPrueba → SeguimientoAdopcion garantiza un proceso controlado.</p>
<h3>Extensibilidad</h3>
<p>Fácil agregar nuevas funcionalidades como notificaciones push, integración con sistemas de pago, o módulos de voluntariado.</p>
<hr>
<h2>6. Resumen de Clases</h2>

# | Clase | Tipo | Propósito Principal
-- | -- | -- | --
1 | Usuario | Abstracta | Clase base para usuarios del sistema
2 | Adoptante | Concreta | Personas que adoptan mascotas
3 | Veterinario | Concreta | Profesionales veterinarios
4 | Mascota | Concreta | Mascotas disponibles o adoptadas
5 | Refugio | Concreta | Administración de refugios
6 | SolicitudAdopcion | Concreta | Solicitudes de adopción
7 | Adopción | Concreta | Adopciones aprobadas
8 | ConvivenciaPrueba | Concreta | Períodos de prueba
9 | SeguimientoAdopcion | Concreta | Seguimiento post-adopción
10 | Devolución | Concreta | Devoluciones de mascotas
11 | HistorialAdopcion | Concreta | Historial completo
12 | EventoMedico | Concreta | Eventos médicos
13 | RegistroVacunacion | Concreta | Historial de vacunas
14 | Vacuna | Concreta | Vacunas individuales
15 | Mensaje | Concreta | Mensajería directa
16 | Notificación | Concreta | Notificaciones automáticas
17 | EventoRefugio | Concreta | Eventos organizados
18 | Reseña | Concreta | Reseñas de adoptantes
19 | Reporte | Concreta | Reportes estadísticos


<p><strong>Total: 19 clases</strong> (1 abstracta, 18 concretas)</p>
<hr>
<p><strong>Documento generado para el Sistema de Adopción de Mascotas</strong><br>
<strong>Versión Unificada - 2024</strong></p></body></html><!--EndFragment-->
</body>
</html>
***
[![](https://mermaid.ink/img/pako:eNqtWt1u28oRfhWCwAGU458TyU7jCGkAHUtOBNiWIcm-aH0uVuRI3oDiqktScJP6AXrd5-jFeQa_WGeXS5ErDn-UVBc2xdnZn2_-Z_Xd9YQPbt_1AhZFQ85Wkq0fQwc_v_zi_JX4OJfXg9nI-V39uZ_dD6bjCTkunST9qyd37qOESS6c7-lL9fn4kS2iWDIv_vQpf3vCw9jhvhlfeI9DebhyQrFeSCi_hzXjQfl1DAEsRViY6IiH3ONMziDiIuy8KVA8kJIk4B4TFvBvTN6BXPIgI74UD1qL2cz5MpqOhoPhYOYMDwVv4ItNzMIYivAZoHa08tnZBoKA-wSIPpfgeXhKAjC-EQ98yyH0WYG6ECJAGoTwhX8VEUmZoDCjGxZ5ImZRaea__-FsJCxBQojwF-hHkQhQIjGT6ixqV511OsmbstQuRbjlWz3FnUxgwaixngiXXK7rJ_RhK4ItSLNhakgu9nG4FDUDffjK5BQieP1zn_5SFucDxICI7NuDEWiBeoBIEV2INoCwIJn5EFFCjzYi5AuuR5TWncIyWRXXPJKw4spA5QgBj8UN-NwT2fGOHdBvLbw2KEgmH5iXhCwfuNXf31gzp7DOYJXwNVfzdJiRFS2AaboXkc5dJVO2UmqLg7dc2zA1Zy7yaBDxVch8Fh1uz87NYHY5mQ9aWrBZkRC3oRzg6LSYCYJk39je9GAL2gyM4JlQrZit2eufFAHWG8DIoKREbBM89Jda5UZGAYE0_qWIBaGVTyhWITm7DmDFLJfjM3R4S_CeCNoOi5hZxlClyrkijTRLJ-W0dQf1fU_XCRVPR13hYTrqREWaWMToBeUXc6Ig8z4QdeqGmbUOV8Hp6Or-c-sgYkAhVLAEV5MKejwhFasurJTicH3grlQYJGy5D5QqoQp6km_sDeRerJWjT-N7zdAVag4ugL4rjVqJvwsyUfbGmlr7GFnw6qRXWimVUJ5rI2QMHRWFLZ2RKxZq9dUaaStmK5W5m04uR7OJSj4Gw8nd5fj1P7ctNad0UkKHdmNaOLjqxCU3eWq-KqM379ci5ltGqh8qjS-8RLuwyApYUiyY7NixCZdHpDt6PksKu0QFz6QyAosPtixIVIKy3rA4i7Kd6iygBsyM9FNY1mUTOc7EUlUw54keGgkXvkgTsAIES1xIW9HOJIoAYT7maXzEELYJBGhfDYayzZ_rHGgNyKV0kUB7_xjVQshhG6tslEb0iu_LzU-kVsshJ9JiR0KUBLRGi0UEMlXpYkzNcmGTAL-hJGBou8ktTX1G_HzIxvi4rdaKbLvUSb7BTlib8xYyvTovko9qIw8D0xJNNtEypgw_3KtGtKTQ7p_5mmWJYk0Keci592LJ1W5fnXyLxaHIypcqY76zt1Oj0ENVtSQV8OXEn3EpuSqT8xW9ragNwkOIWRDUJG6ltY9QLphOMpmvXFGHj4oTdEhQTVrTIdK3QdDGeZQSOQLy3Zj2ib2K7STch4CskLV8wl6xVjof6TmVjQcQiz0fEqh57oSc406LqUirROPzaDbXycXN67-H48u2FVIx7yZwTsmHgVziyaEukepSyDy9ZatQYPrnUVWSZFhB0a6rrqRHD8X8r8leYrInzSojKBMhQP8Z0nx6GbStLBPq7HKiahso191kAZEOahZPZoCmRVDuDBgNNQ4xSsfZ9ZNJlS-x0FSemhd7AnuFfuoIzCQPyv9WFfumM6NHUk0ZTaiqkErUQn6lWyJUHmFC0NWe5bdoAoUoNCmuBdXzq0oZlMM1ANgtTxZ4SbCLQHo3tkJhAqV8qSckbltIfmClOrm5v0UvcEi9cQNhxL5SzU5DIRRwzVFvKECUI6DIWcREcw7RckmgFW_FCC1CndHOOaw3VKsuSkgX4wncSMjLqXUA1kuDvDlyRSZ9rXhIB0DxYTa4ESrzqzGBWxM-K0y9SG7ftFdA1hIrps3CYEnsNfDvsKTSjjBWyewUAr2SlZoceRKYLG6EsINKsi0SRoqEYj7kBmGA4XQ8uR1c4_MhQbW681MRVSsbQmRU3dHiJGgdUptDcbKg1cxjG6bcGAYX5bFK1EzEaQD1rbCqRXxoSMUpPVQYirQL04MI_ysP0-A764KPuT8g46um_HQ7AJ19jZV5QuUClZ2C8iaqOnVHWuILvrsRqWrpl6mZqZCcdOuVRFJ30UgkNeUwjS8z_UAjILMGZjc18-GfdVqz17w0uY6udrjKPFlE9laIcXkJBVHTWJ1276VZ8KxOjap9N7yiCaNntIuDHNl0dD1QLmykL0HVjejt5bi5Qsgujz_-6-SkcBnad55AQubDrUHFKzZ7WOsNtu2uZ9710e0-us7JySd8ent6-it-yW59-k7WNW5ksTcOqjxrZrLdfN_JusWNjJmhqA0qpWhkKLeC-44Ejy_gQHTbXp9lEFae2lSM_bQzWc3U1cctFTONfC0PXsNa4NgwifbGNwwzkUa-LB40L6Seys0K62itBaMuB-aD2_moUTS5IbbES0XfFqwWwjpUtGDKwUqDD7TgyeoM5Am3r_9lvxVxruW0kuQftIAfupApw7q3u64NYASq3thyUFae6Vwdb7lhjlqbgA-OrstrJlBPVJdXwfOPBHcAJWazprWBQoMzW9k0sWX9AbqWw-WhnkayBo5iNGnLY_vo9N7CF86hAeZhNB9Nx7etfgdUXLLeZNYi5OgIMktrYNzzoVk-24rXNEsQAd3jaMVTpSAFM2-Y4f9heqYzOWsR20sBow4IVdrnLtfCljA1W43krmBxMCYfeKAv49l8Mh0PrhtPVDCvauPx9f3cFhpZis49rZJSlnIwavLzRb1rxW35CZu_NWy3k_n4qnVzytK83T5yMLIEtO9kVxAOc4_dleS-21-yIIJjdw1yzdR3V9cmj278BGt4dPv46MOSoZ97dB_DF-TbsPBvQqzdfox--NiVIlk9ZV-SjaobzC82dyP0pd6lSMLY7ffO9Qxu_7v77PZPum_PT8_Pe-cfer3zXvfs_cVfjt1_4vveWe_0_H33ffdDt_v-7Kx38XLsftOr9k7fnr17d3Zx9vbi3YfeRe_83bGLqoyCuTE_GlX_Xv4HrtG3KQ?type=png)](https://mermaid.live/edit#pako:eNqtWt1u28oRfhWCwAGU458TyU7jCGkAHUtOBNiWIcm-aH0uVuRI3oDiqktScJP6AXrd5-jFeQa_WGeXS5ErDn-UVBc2xdnZn2_-Z_Xd9YQPbt_1AhZFQ85Wkq0fQwc_v_zi_JX4OJfXg9nI-V39uZ_dD6bjCTkunST9qyd37qOESS6c7-lL9fn4kS2iWDIv_vQpf3vCw9jhvhlfeI9DebhyQrFeSCi_hzXjQfl1DAEsRViY6IiH3ONMziDiIuy8KVA8kJIk4B4TFvBvTN6BXPIgI74UD1qL2cz5MpqOhoPhYOYMDwVv4ItNzMIYivAZoHa08tnZBoKA-wSIPpfgeXhKAjC-EQ98yyH0WYG6ECJAGoTwhX8VEUmZoDCjGxZ5ImZRaea__-FsJCxBQojwF-hHkQhQIjGT6ixqV511OsmbstQuRbjlWz3FnUxgwaixngiXXK7rJ_RhK4ItSLNhakgu9nG4FDUDffjK5BQieP1zn_5SFucDxICI7NuDEWiBeoBIEV2INoCwIJn5EFFCjzYi5AuuR5TWncIyWRXXPJKw4spA5QgBj8UN-NwT2fGOHdBvLbw2KEgmH5iXhCwfuNXf31gzp7DOYJXwNVfzdJiRFS2AaboXkc5dJVO2UmqLg7dc2zA1Zy7yaBDxVch8Fh1uz87NYHY5mQ9aWrBZkRC3oRzg6LSYCYJk39je9GAL2gyM4JlQrZit2eufFAHWG8DIoKREbBM89Jda5UZGAYE0_qWIBaGVTyhWITm7DmDFLJfjM3R4S_CeCNoOi5hZxlClyrkijTRLJ-W0dQf1fU_XCRVPR13hYTrqREWaWMToBeUXc6Ig8z4QdeqGmbUOV8Hp6Or-c-sgYkAhVLAEV5MKejwhFasurJTicH3grlQYJGy5D5QqoQp6km_sDeRerJWjT-N7zdAVag4ugL4rjVqJvwsyUfbGmlr7GFnw6qRXWimVUJ5rI2QMHRWFLZ2RKxZq9dUaaStmK5W5m04uR7OJSj4Gw8nd5fj1P7ctNad0UkKHdmNaOLjqxCU3eWq-KqM379ci5ltGqh8qjS-8RLuwyApYUiyY7NixCZdHpDt6PksKu0QFz6QyAosPtixIVIKy3rA4i7Kd6iygBsyM9FNY1mUTOc7EUlUw54keGgkXvkgTsAIES1xIW9HOJIoAYT7maXzEELYJBGhfDYayzZ_rHGgNyKV0kUB7_xjVQshhG6tslEb0iu_LzU-kVsshJ9JiR0KUBLRGi0UEMlXpYkzNcmGTAL-hJGBou8ktTX1G_HzIxvi4rdaKbLvUSb7BTlib8xYyvTovko9qIw8D0xJNNtEypgw_3KtGtKTQ7p_5mmWJYk0Keci592LJ1W5fnXyLxaHIypcqY76zt1Oj0ENVtSQV8OXEn3EpuSqT8xW9ragNwkOIWRDUJG6ltY9QLphOMpmvXFGHj4oTdEhQTVrTIdK3QdDGeZQSOQLy3Zj2ib2K7STch4CskLV8wl6xVjof6TmVjQcQiz0fEqh57oSc406LqUirROPzaDbXycXN67-H48u2FVIx7yZwTsmHgVziyaEukepSyDy9ZatQYPrnUVWSZFhB0a6rrqRHD8X8r8leYrInzSojKBMhQP8Z0nx6GbStLBPq7HKiahso191kAZEOahZPZoCmRVDuDBgNNQ4xSsfZ9ZNJlS-x0FSemhd7AnuFfuoIzCQPyv9WFfumM6NHUk0ZTaiqkErUQn6lWyJUHmFC0NWe5bdoAoUoNCmuBdXzq0oZlMM1ANgtTxZ4SbCLQHo3tkJhAqV8qSckbltIfmClOrm5v0UvcEi9cQNhxL5SzU5DIRRwzVFvKECUI6DIWcREcw7RckmgFW_FCC1CndHOOaw3VKsuSkgX4wncSMjLqXUA1kuDvDlyRSZ9rXhIB0DxYTa4ESrzqzGBWxM-K0y9SG7ftFdA1hIrps3CYEnsNfDvsKTSjjBWyewUAr2SlZoceRKYLG6EsINKsi0SRoqEYj7kBmGA4XQ8uR1c4_MhQbW681MRVSsbQmRU3dHiJGgdUptDcbKg1cxjG6bcGAYX5bFK1EzEaQD1rbCqRXxoSMUpPVQYirQL04MI_ysP0-A764KPuT8g46um_HQ7AJ19jZV5QuUClZ2C8iaqOnVHWuILvrsRqWrpl6mZqZCcdOuVRFJ30UgkNeUwjS8z_UAjILMGZjc18-GfdVqz17w0uY6udrjKPFlE9laIcXkJBVHTWJ1276VZ8KxOjap9N7yiCaNntIuDHNl0dD1QLmykL0HVjejt5bi5Qsgujz_-6-SkcBnad55AQubDrUHFKzZ7WOsNtu2uZ9710e0-us7JySd8ent6-it-yW59-k7WNW5ksTcOqjxrZrLdfN_JusWNjJmhqA0qpWhkKLeC-44Ejy_gQHTbXp9lEFae2lSM_bQzWc3U1cctFTONfC0PXsNa4NgwifbGNwwzkUa-LB40L6Seys0K62itBaMuB-aD2_moUTS5IbbES0XfFqwWwjpUtGDKwUqDD7TgyeoM5Am3r_9lvxVxruW0kuQftIAfupApw7q3u64NYASq3thyUFae6Vwdb7lhjlqbgA-OrstrJlBPVJdXwfOPBHcAJWazprWBQoMzW9k0sWX9AbqWw-WhnkayBo5iNGnLY_vo9N7CF86hAeZhNB9Nx7etfgdUXLLeZNYi5OgIMktrYNzzoVk-24rXNEsQAd3jaMVTpSAFM2-Y4f9heqYzOWsR20sBow4IVdrnLtfCljA1W43krmBxMCYfeKAv49l8Mh0PrhtPVDCvauPx9f3cFhpZis49rZJSlnIwavLzRb1rxW35CZu_NWy3k_n4qnVzytK83T5yMLIEtO9kVxAOc4_dleS-21-yIIJjdw1yzdR3V9cmj278BGt4dPv46MOSoZ97dB_DF-TbsPBvQqzdfox--NiVIlk9ZV-SjaobzC82dyP0pd6lSMLY7ffO9Qxu_7v77PZPum_PT8_Pe-cfer3zXvfs_cVfjt1_4vveWe_0_H33ffdDt_v-7Kx38XLsftOr9k7fnr17d3Zx9vbi3YfeRe_83bGLqoyCuTE_GlX_Xv4HrtG3KQ)
