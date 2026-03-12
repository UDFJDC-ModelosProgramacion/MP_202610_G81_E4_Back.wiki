### Reglas de Negocio 

### - userService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateUser|  |
| UpdateUser|  |
| DeleteUser|  |
### - adopterService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateAdopter|  |
| UpdateAdopter|  |
| DeleteAdopter|  |
### - petService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreatePet|  |
| UpdatePet|  |
| DeletePet|  |
### - messageService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateMessage|  |
| UpdateMessage|  |
| DeleteMessage|  |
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
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateAdoptionHistory|  |
| UpdateAdoptionHistory|  |
| DeleteAdoptionHistory|  |
### - adoptionTrackingService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateAdoptionTracking|  |
| UpdateAdoptionTracking|  |
| DeleteUserAdoptionTracking|  |
### - adoptionRequestService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateAdoptionRequest|  |
| UpdateAdoptionRequest|  |
| DeleteAdoptionRequest|  |
### - devolutionService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateDevolution|  |
| UpdateDevolution|  |
| DeleteDevolution|  |
### - medicalEventService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateMedicalEvent|  |
| UpdateMedicalEvent|  |
| DeleteMedicalEvent|  |
### - notificationService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateNotification|  |
| UpdateNotification|  |
| DeleteNotification|  |
### - reportService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateReport|  |
| UpdateReport|  |
| DeleteReport|  |
### - reviewService():
**Responsable:** Juliana Sofia Lopez
| Métodos| Reglas |
| ------ | ------ |
| CreateReview| Calificación de 1-5 |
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
| CreateShelterEvent| Fechas validas   |
| UpdateShelterEvent| Editar datos  |
| SearchShelterEvent| Mostrar los eventos registrados del refugio con el id|
| SearchShelterEvents| Mostrar los eventos almacenados |
| DeleteShelterEvent| Si ta ocurrio el evento |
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
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateVaccinationRecord|  |
| UpdateVaccinationRecord|  |
| DeleteVaccinationRecord|  |
### - vaccineService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateVaccine|  |
| UpdateVaccine|  |
| DeleteVaccine|  |
### - vetterinarianService():
**Responsable:**
| Métodos| Reglas |
| ------ | ------ |
| CreateVetterinarian|  |
| UpdateVetterinarian|  |
| DeleteVetterinarian|  |