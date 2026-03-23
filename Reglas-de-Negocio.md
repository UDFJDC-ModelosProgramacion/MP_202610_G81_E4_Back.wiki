### Reglas de Negocio 

### - userService():
**Responsable:**  Javier Rodríguez Rincón
| Métodos| Reglas |
| ------ | ------ |
| CreateUser| Un usuario solo puede tener un correo electrónico. |
| CreateUser| El correo electrónico debe tener un formato válido. |
| CreateUser| Un usuario debe tener una contraseña de mínimo 8 caracteres. |
| CreateUser| Un usuario debe tener un nombre, no puede ser null. |
| UpdateUser| El cambio de la información del Usuario debe ser único. |
| UpdateUser| No se puede actualizar por un correo o telefono existente. |
| DeleteUser| Un usuario solo se puede eliminar si no tiene adopciones activas. |
| DeleteUser| Un usuario solo se puede eliminar si no tiene mensajes pendientes. |
### - adopterService():
**Responsable:**  Javier Rodríguez Rincón
| Métodos| Reglas |
| ------ | ------ |
| CreateAdopter| El adoptante debe tener una edad mínima de 18 años. |
| CreateAdopter| El adoptante debe tener una dirección y tipo de vivienda válido. |
| CreateAdopter| El adoptante debe heredar las validaciones de User. |
| UpdateAdopter| No se puede cambiar el AdopterID. |
| UpdateAdopter| Se debe validar la capacidad para nuevas mascotas. |
| UpdateAdopter| Los atributos hasChildren y hasOtherPets son booleanos. |
| DeleteAdopter| Solo se puede eliminar si no tiene adopciones pendientes. |
| DeleteAdopter| Solo se puede eliminar si no tiene adopciones activas.  |
| DeleteAdopter| Solo se puede eliminar si no tiene ningún periodo de prueba activo. |
### - petService():
**Responsable:**  Sebastian Castañeda Bello
| Métodos| Reglas |
| ------ | ------ |
| CreatePet| Una mascota solo puede registrarse si está asociada a un refugio existente. |
| CreatePet| No se puede registrar dos mascotas con la misma información identificadora dentro del mismo refugio. |
| CreatePet| Una mascota registrada debe quedar inicialmente disponible para adopción. |
| UpdatePet| El estado de una mascota solo puede cambiar si el cambio es consistente con el proceso de adopción. |
| UpdatePet| La información básica de la mascota puede actualizarse mientras la mascota esté registrada en el refugio. |
| DeletePet| No se puede eliminar una mascota que tenga solicitudes de adopción registradas. |
| DeletePet| No se puede eliminar una mascota que tenga eventos médicos registrados. |
### - messageService():
**Responsable:**  Javier Rodríguez Rincón
| Métodos| Reglas |
| ------ | ------ |
| CreateMessage| El subject no puede ser vacío. |
| CreateMessage| Debe contener máximo 1000 caracteres. |
| CreateMessage| No se puede enviar mensajes a si mismo. |
| UpdateMessage| Solo el sender puede editarse y dentro de los primeros 15 minutos, suponiendo que no haya sido leído. |
| UpdateMessage| No se puede cambiar la persona que recibe el mensaje. |
| DeleteMessage| Solo se puede eliminar por el sender y quedaría registro en la BD. |
### - adoptionService():
**Responsable:** Juliana Sofia Lopez
| Métodos| Reglas |
| ------ | ------ |
| CreateAdoption| Mascota disponible con los datos de la misma|
| UpdateAdoption| Cambiar estado de la mascota|
| SearchAdoption| Debe tener un id y ese no puede ser nulo|
| SearchAdoptions|Mostar registros de todos los procesos de adopción|
| DeleteAdoption| Si termina el proceso de adopcion|
### - adoptionHistoryService():
**Responsable:** Lucero Riaño Gómez
| Métodos| Reglas |
| ------ | ------ |
| CreateAdoptionHistory| No se puede crear un historial sin una adopcion asociada|
| CreateAdoptionHistory| La razón no puede ser nula o vacía|
| DeleteAdoptionHistory| No se puede eliminar un historial que no existe|
### - adoptionTrackingService():
**Responsable:** Lucero Riaño Gómez
| Métodos| Reglas |
| ------ | ------ |
| CreateAdoptionTracking| No se puede crear un seguimiento sin una adopcion asociada|
| CreateAdoptionTracking| La frecuencia no puede ser nula o vacía|
| UpdateAdoptionTracking| La fecha de próxima revisión no puede ser nula|
| DeleteUserAdoptionTracking| No se puede eliminar un seguimiento que no existe|
### - adoptionRequestService():
**Responsable:**  Sebastian Castañeda Bello
| Métodos| Reglas |
| ------ | ------ |
| CreateAdoptionRequest| Un adoptante no puede crear múltiples solicitudes activas para la misma mascota. |
| CreateAdoptionRequest| Solo se pueden crear solicitudes para mascotas que estén disponibles para adopción. |
| UpdateAdoptionRequest| Una solicitud que ya fue aprobada o rechazada no puede volver a ser evaluada. |
| DeleteAdoptionRequest| No se puede eliminar una solicitud de adopción que ya haya sido aprobada. |
| DeleteAdoptionRequest| Solo el adoptante que creó la solicitud puede eliminarla mientras esté pendiente. |
### - devolutionService():
**Responsable:** Lucero Riaño Gómez
| Métodos| Reglas |
| ------ | ------ |
| CreateDevolution|No se puede crear una devolución sin una adopción asociada|
| CreateDevolution|El motivo no puede ser nulo o vacío|
| CreateDevolution|No puede existir más de una devolución para lamisma adopción|
| DeleteDevolution|No se puede eliminar una devolución que no existe|
### - medicalEventService():
**Responsable:** Sebastian Castañeda Bello
| Métodos| Reglas |
| ------ | ------ |
| CreateMedicalEvent| Un evento médico solo puede registrarse para una mascota existente |
| CreateMedicalEvent| Solo un veterinario registrado puede crear eventos médicos |
| CreateMedicalEvent| Solo se pueden registrar eventos médicos que ya hayan ocurrido para la mascota |
| UpdateMedicalEvent| Un evento médico solo puede actualizarse para corregir o complementar información clínica |
| UpdateMedicalEvent| La mascota asociada al evento médico no puede modificarse después de creado |
| DeleteMedicalEvent| No se puede eliminar un evento médico que forme parte del historial clínico |
| DeleteMedicalEvent| Solo el veterinario responsable o el refugio pueden eliminar el evento |
### - notificationService():
**Responsable:**  Javier Rodríguez Rincón
| Métodos| Reglas |
| ------ | ------ |
| CreateNotification| Para crear una notificación debe existir el usuario. |
| CreateNotification| Debe ser un tipo de notificación válido. Mensaje no vacío. |
| UpdateNotification| Solo se puede marcar como leída y no se puede cambiar el mensaje. |
| DeleteNotification| Solo puede ser eliminada por el usuario propietario y debe ser >30 días. |
### - reportService():
**Responsable:** Lucero Riaño Gómez 
| Métodos| Reglas |
| ------ | ------ |
| CreateReport|No se puede crear un reporte sin un refugio asociado|
| CreateReport|El tipo de reporte no puede ser nulo o vacío|
| CreateReport|La fecha de inicio no puede ser posterior a la fecha de fin|
| DeleteReport|No se puede eliminar un reporte que no existe|
### - reviewService():
**Responsable:** Juliana Sofia Lopez
| Métodos| Reglas |
| ------ | ------ |
| CreateReview| Se crea la reseña cuando tenga una calificacion de 1 a 5, esta no puede ser nula o vacio|
| UpdateReview| Modificar comentario |
| SearchReview| Se muestra el comentario con su id|
| SearchReviews| Muestra todos los comentarios almacenados|
| DeleteReview| Solo lo hara el autor/ administrador |
### - shelterService():
**Responsable:** Juliana Sofia Lopez
| Métodos| Reglas |
| ------ | ------ |
| CreateShelter| Datos obligatorios del refugio |
| UpdateShelter| Modificar Datos |
| SearchShelter| Cambiar estado de la mascota|
| SearchShelters| Muestra todos los refugios almacenados|
| DeleteShelter| Si no tiene mascotas/adoptantes |
### - shelterEventService():
**Responsable:** Juliana Sofia Lopez
| Métodos| Reglas |
| ------ | ------ |
| CreateShelterEvent| Validar fechas validas   |
| UpdateShelterEvent| Permitir editar datos del evento |
| SearchShelterEvent| Mostrar los eventos registrados del refugio con el id|
| SearchShelterEvents| Mostrar los eventos almacenados |
| DeleteShelterEvent| Si ya ocurrio el evento |
### - trialStayService():
**Responsable:** Juliana Sofia Lopez
| Métodos| Reglas |
| ------ | ------ |
| CreateTrialStay| Trial Stay no null, startDate y endDate son obligatorias y adopción obligatoria |
| UpdateTrialStay| Solo pueden consultar los trial stays existentes y modificar los datos|
| SearchTrialStay| Obtiene los periodos de las pruebas de la mascota con el id |
| SearchTrialStays| Permitir listar todos los trialStays|
| DeleteTrialStay| No se puede eliminar si tiene adopciones asociadas|
### - vaccinationRecordService():
**Responsable:** Sebastian Castañeda Bello
| Métodos| Reglas |
| ------ | ------ |
| CreateVaccinationRecord| Una mascota solo puede tener un único registro de vacunación. |
| CreateVaccinationRecord| No se puede crear un registro de vacunación para una mascota que no exista en el sistema. |
| CreateVaccinationRecord| El registro de vacunación debe crearse cuando la mascota es registrada en el sistema. |
| UpdateVaccinationRecord| El registro de vacunación solo puede actualizarse mediante la adición o modificación de vacunas registradas. |
| UpdateVaccinationRecord| Solo un veterinario puede actualizar el registro de vacunación de una mascota. |
| DeleteVaccinationRecord| No se puede eliminar un registro de vacunación que tenga vacunas registradas. |
| DeleteVaccinationRecord| No se puede eliminar el registro de vacunación mientras la mascota esté registrada en el sistema. |
### - vaccineService():
**Responsable:** Sebastian Castañeda Bello
| Métodos| Reglas |
| ------ | ------ |
| CreateVaccine| Una vacuna solo puede registrarse si está asociada a un registro de vacunación existente. |
| CreateVaccine| Solo un veterinario registrado puede aplicar y registrar una vacuna. |
| CreateVaccine| No se puede registrar más de una vez la misma vacuna para la misma mascota en la misma fecha. |
| UpdateVaccine| La fecha de la próxima aplicación debe ser posterior a la fecha de aplicación de la vacuna. |
| DeleteVaccine| No se puede eliminar una vacuna que forme parte del historial de vacunación de una mascota. |
| DeleteVaccine| Solo el veterinario que registró la vacuna o el refugio responsable puede eliminar el registro. |
### - vetterinarianService():
**Responsable:**  Javier Rodríguez
| Métodos| Reglas |
| ------ | ------ |
| CreateVetterinarian| NewVeterinario debe tener una licencia profesional válida. |
| CreateVetterinarian| Especialidad de lista predefinida. |
| CreateVetterinarian| Debe tener asociado a un Shelter. |
| CreateVetterinarian| Disponibilidad no vacía. |
| UpdateVetterinarian| Imposibilidad para cambiar la primaryKey (VeterinarianID). |
| UpdateVetterinarian| En caso de cambio de especialidad, debe ser por una válida. |
| DeleteVetterinarian| Solo se puede eliminar un Veterinario en caso tal de no tener adopciones asignadas. |
| DeleteVetterinarian| Solo se puede eliminar un Veterinario en caso tal de no tener un evento médico pendiente. |
| DeleteVetterinarian| Solo se puede eliminar un Veterinario si no tiene una vacuna programada. |