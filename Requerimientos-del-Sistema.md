# Especificación de requisitos de software
**Proyecto:**  Sistema de Gestión de Parqueaderos

**Alumno:** Freddy Stalin Villavicencio Espinoza

<p align="justify">A continuación se establece y se da a conocer los requerimientos, características y funcionalidades del Sistema de Gestión de Parqueaderos.</p>

## 1. Alcance del proyecto
El Sistema de Gestión de Parqueos.
<p align="justify">Es un sistema web, desarrollado en su parte de back-end en JAVA y su front-end en HTML. Este sistema se implementará en la ciudad de Loja, para la correcta gestión de un parqueadero privado. Los empleados o propietarios de los parqueaderos usan el sistema para gestionar la información de su negocio, además pueden realizar el alquiler de un espacio de parqueo a través de una interfaz web. Un conductor podrá visualizar desde cualquier parte de la ciudad los espacios disponibles en los diferentes parqueaderos, además el sistema permitirá realizar el pago por el tiempo que el vehículo ocupó el espacio de parqueo. Más adelante se detallan todas la funcionalidades del sistema.</p>

## 2. Descripción general
El Sistema de Gestión de Parqueaderos esta compuesto por los siguientes módulos:

|Módulo|Descripción|
|:----:|:---------:|
|Información al conductor|Permite que los conductores estén informados sobre la disponibilidad de parqueos|
|Gestión del parqueadero|Permite el registro y administración de parqueaderos|
|Gestión del cobro|Permite el cobro por el servicio de parqueo a un cliente|

### 2.1. Usuarios del Sistema
Se identificaron los siguientes usuario que usarán el sistema:

|Usuario|Tipo de usuario|
|:-----:|:-------------:|
|Administrador de parqueadero|Directo|
|Conductor|Directo|

En el diagrama de casos de uso se especifica las funciones que prodrá realizar cada uno de los usuarios.
## 3. Requisitos del Sistema
### 3.1. Módulo de Información al conductor

### FR-001 El sistema debe obtener y mostrar los parqueaderos con espacios disponibles

|ID. REQUERIMIENTO|fr-001|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema deberá obtener y mostrar al conductor los parqueaderos que tengan al menos un espacio disponible</p>|
|**ENTRADAS**|<p align="justify">Interacción con la interfaz de usuario</p>|
|**PROCESO**|<p align="justify">El sistema hace una consulta a la base de datos para recuperar los parqueaderos que tengan espacios disponibles</p>|
|**SALIDAS**|<p align="justify">Lista de parqueaderos con espacios disponibles ordenados según los siguientes criterios: Cercanía del parqueadero y Precios de los parqueaderos</p>|
|**PRIORIDAD**|Alta|
|**DEPENDENCIAS**||

### FR-002 El sistema debe obtener y mostrar el tiempo en que un parqueadero en específico se queda sin espacios disponibles

|ID. REQUERIMIENTO|fr-002|
|:----------------|:-------|
|**DESCRIPCIÓN**|<p align="justify">El sistema deberá mostrar al conductor el tiempo en que un parqueadero en específico se queda sin espacios disponibles</p>|
|**ENTRADAS**|<p align="justify">Parqueadero seleccionado</p>|
|**PROCESO**|<p align="justify">El sistema hace una consulta a la base de datos para recuperar el tiempo en que un parqueadero en específico se queda sin espacios disponibles</p>|
|**SALIDAS**|<p align="justify">Tiempo en que el parqueadero seleccionado se queda sin espacios disponibles</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**||

### FR-003 El sistema debe obtener y mostrar las horas del día en que un parqueadero en específico generalmente tiene espacios disponibles

|ID. REQUERIMIENTO|fr-003|
|:----------------|:-------|
|**DESCRIPCIÓN**|<p align="justify">El sistema deberá mostrar al conductor las horas del día en que un parqueadero en específico generalmente tiene espacios disponibles</p>|
|**ENTRADAS**|<p align="justify">Parqueadero seleccionado</p>|
|**PROCESO**|<p align="justify">El sistema hace una consulta a la base de datos para recuperar las horas del día en que un parqueadero en específico generalmente tiene espacios disponibles</p>|
|**SALIDAS**|<p align="justify">Horas del día en que el parqueadero seleccionado generalmente tiene espacios disponibles</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**||

### FR-004 Reserva de un espacio de parqueo

|ID. REQUERIMIENTO|fr-004|
|:----------------|:-------|
|**DESCRIPCIÓN**|<p align="justify">El sistema debe permitir a un conductor (que sea socio)  reservar un y solo un espacio de parqueo a la vez</p>|
|**ENTRADAS**|<p align="justify">Parqueadero seleccionado, Número de tarjeta digital</p>|
|**PROCESO**|<p align="justify">Para proceder a su reserva un conductor: Selecciona el parqueadero de una lista [FR-001], Ingresa el número de la tarjeta digital para indicar que es socio, Confirma la reserva de un espacio de parqueo (el conductor tendrá 10 min desde el momento de la reserva para llegar al parqueadero, caso contrario se elimina la reserva de forma automática)</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Actualización del número de parqueos disponibles en la base de datos, Mensaje de proceso exitoso, Datos de la reserva. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**||

### 3.2. Módulo de Gestión de Parqueadero
### FR-005 Registro de parqueadero

|ID. REQUERIMIENTO|fr-005|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema debe permitir a un propietario o empleado de un parqueadero registrar su empresa</p>|
|**ENTRADAS**|<p align="justify">Datos de la empresa: Nombre, Ubicación (dirección, latitud y longitud), Número de parqueos disponibles, Precio de los parqueos, Detalles sobre servicios adicionales, Usuario, Contraseña</p>|
|**PROCESO**|<p align="justify">Se presentará un formulario para el registro de la empresa en el sistema</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Almacenamiento de datos de la empresa en la base de datos, Mensaje de creación exitosa. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Alta|
|**DEPENDENCIAS**||

### FR-006 Logueo de administrador del parqueadero

|ID. REQUERIMIENTO|fr-006|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">Es el proceso que debe realizar el administrador del parqueadero al momento de loguearse en el sistema</p>|
|**ENTRADAS**|<p align="justify">Usuario, Contraseña</p>|
|**PROCESO**|<p align="justify">El administrador del parqueadero ingresa al sistema con su usuario y contraseña. Se comprueba si los datos ingresados corresponden a los datos almacenados en la base de datos</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Interfaz correspondiente. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Alta|
|**DEPENDENCIAS**|fr-005|

### FR-007 Actualizar la no disponibilidad de un espacio de parqueo

|ID. REQUERIMIENTO|fr-007|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">Es el proceso en el que el administrador del parqueadero cambia la disponibilidad de un espacio de parqueo a no disponible</p>|
|**ENTRADAS**|<p align="justify">Espacio de parqueo con estado disponible</p>|
|**PROCESO**|<p align="justify">Para cambiar la disponibilidad de un espacio de parqueo un administrador: Selecciona el espacio de parqueo requerido, Asigna el espacio de parqueo disponible al conductor</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Actualización del número de parqueos disponibles en la base de datos, Mensaje de asignación exitosa. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Alta|
|**DEPENDENCIAS**|fr-006|

### FR-008 Actualizar la disponibilidad de un espacio de parqueo

|ID. REQUERIMIENTO|fr-008|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">Es el proceso en el que el administrador del parqueadero cambia la disponibilidad de un espacio de parqueo a disponible</p>|
|**ENTRADAS**|<p align="justify">Espacio de parqueo con estado no disponible</p>|
|**PROCESO**|<p align="justify">Para cambiar la disponibilidad de un espacio de parqueo un administrador: Selecciona el espacio de parqueo requerido, Elimina la asignación del espacio de parqueo</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Actualización del número de parqueos disponibles en la base de datos, Almacenamiento en la base de datos sobre el uso del espacio de parqueo, Valor por cobrar, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Alta|
|**DEPENDENCIAS**|fr-006|

### FR-009 Cambiar el número de espacios disponible en un parqueadero

|ID. REQUERIMIENTO|fr-009|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">Es el proceso en el que el administrador del parqueadero cambia el número de espacios de parqueo disponibles</p>|
|**ENTRADAS**|<p align="justify">Nuevo número de espacios disponibles</p>|
|**PROCESO**|<p align="justify">Se presentará un formulario para el cambio del número de espacios de parqueo disponibles</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Actualización del número de espacios de parqueo disponibles en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**|fr-006|

### FR-010 Cambiar el precio de los espacios de parqueo

|ID. REQUERIMIENTO|fr-010|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">Es el proceso en el que el administrador del parqueadero cambia el precio de los espacios de parqueo</p>|
|**ENTRADAS**|<p align="justify">Nuevo precio de los espacios de parqueo</p>|
|**PROCESO**|<p align="justify">Se presentará un formulario para el cambio del precio de los espacios de parqueo</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Actualización del precio de espacios de parqueo en la base de datoss, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**|fr-006|

### FR-011 El sistema podrá generar informes sobre el uso de los espacios de parqueo

|ID. REQUERIMIENTO|fr-011|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema podrá generar informes sobre el uso de los espacios de parqueo, cuando sea necesario</p>|
|**ENTRADAS**|<p align="justify">Uso de los espacios de parqueo, Filtro de búsqueda</p>|
|**PROCESO**|<p align="justify">Se genera informes de uso de los espacios de parqueo. Los datos se pueden filtrar por: periodos (diario, semanal, mensual, trimestral, semestral, anual)</p>|
|**SALIDAS**|<p align="justify">Informe del uso de los espacios de parqueo con datos consistentes y actualizados según el filtro usado</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**|fr-006|

### FR-012 Establecer políticas de descuentos y promociones

|ID. REQUERIMIENTO|fr-012|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema permitirá establecer políticas de descuentos y promociones a los conductores que usen un espacio de parqueo</p>|
|**ENTRADAS**|<p align="justify">Datos de la política de descuento o promoción</p>|
|**PROCESO**|<p align="justify">Se presentará un formulario para el registro de la promoción o política de descuento</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Almacenamiento de la política de descuento o promoción en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**|fr-006|

### FR-013 Establecer esquema de configuración

|ID. REQUERIMIENTO|fr-013|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema permitirá establecer el esquema de configuración para que la empresa pueda cumplir con sus aspiraciones económicas</p>|
|**ENTRADAS**|<p align="justify">Esquema de configuración seleccionado</p>|
|**PROCESO**|<p align="justify">Para proceder a establecer un esquema de configuración un administrador: Selecciona el esquema de configuración, Guarda los cambios</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Actualización del esquema de configuración en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**|fr-006|

### 3.3. Módulo de Gestión de cobro
### FR-014 Crear tarjeta digital

|ID. REQUERIMIENTO|fr-014|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema permitirá crear tarjetas digitales recargables para un conductor que se quiera convertir en socio</p>|
|**ENTRADAS**|<p align="justify">Saldo inicial de la tarjeta</p>|
|**PROCESO**|<p align="justify">Para proceder a crear una tarjeta digital un administrador: Se mostrará un formulario para la creación de la tarjeta (el número de la tarjeta será de 10 dígitos o un código QR)</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Almacenamiento de la tarjeta digital en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**|fr-006|

### FR-015 Recarga de una tarjeta digital

|ID. REQUERIMIENTO|fr-015|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema permitirá recargar una tarjeta digital</p>|
|**ENTRADAS**|<p align="justify">Número de la tarjeta, Valor para recargar</p>|
|**PROCESO**|<p align="justify">Para proceder a recargar una tarjeta digital un administrador: Se mostrará un formulario para la recarga de la tarjeta</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Actualización del saldo de la tarjeta digital en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**||

### FR-016 Consultar saldo disponible de una tarjeta

|ID. REQUERIMIENTO|fr-016|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema debe permitir a un conductor (que sea socio)  conocer sobre el saldo disponible de una tarjeta</p>|
|**ENTRADAS**|<p align="justify">Número de la tarjeta</p>|
|**PROCESO**|<p align="justify">El sistema hace una consulta a la base de datos para recuperar el saldo disponible de una tarjeta de acuerdo con su número</p>|
|**SALIDAS**|<p align="justify">Saldo de la tarjeta</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**||

### FR-017 El sistema permitirá cobrar al conductor por el tiempo de uso de un espacio de parqueo

|ID. REQUERIMIENTO|fr-017|
|:----------------|:-----|
|**DESCRIPCIÓN**|<p align="justify">El sistema permitirá cobrar al conductor por el tiempo que uso un espacio de parqueo</p>|
|**ENTRADAS**|<p align="justify">Tiempo de uso de un espacio de parqueo, Forma de pago, Política de descuento o promoción</p>|
|**PROCESO**|<p align="justify">Para proceder a cobrar un administrador: Seleccionará la forma de pago, Seleccionará algún descuento o promoción</p>|
|**SALIDAS**|<p align="justify">Si todo es correcto: Actualización del saldo de la tarjeta digital en la base de datos, Mensaje de proceso exitoso. De lo contrario: Mensaje indicando el error</p>|
|**PRIORIDAD**|Media|
|**DEPENDENCIAS**|FR-006|

## 4. Diagrama de casos de uso
![](https://drive.google.com/file/d/1vDtSqwlCBzTWdWbK58U3tRgG2B9hucDx/view?usp=sharing)