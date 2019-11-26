### **ESPECIFICACIÓN DE REQUISITOS**

El enlace al documento de la especificación de requisitos es el siguiente [Documento Requisitos](https://drive.google.com/file/d/1lwQS50q-x-oSi5Uj6okp2GVHnqNHOwgJ/view?usp=sharing)

A continuación se muestran los requisitos que el sistema deberá de cubrir de manera más informal:

 **1. Reservar box**
     
     Los clientes de los talleres pueden llamar por teléfono para reservar un box, y le atenderá el
     jefe de taller.
     Si el usuario llega con tiempo al taller se le asigna el box y el jefe de taller lo marca como
     ocupado y le asigna un mecánico; si el cliente se retrasa al menos 20 minutos al llegar al box,
     el sistema cancela inmediatamente la reserva y la pone en estado de disponible.

 **2. Visualizar turnos del box por día**

     El jefe de taller tiene a su disposición una aplicación donde aparecen los diez turnos que cada
     box tiene al día.

 **3. Realizar estadísticas**

     La cadena de talleres está interesada en la realización de determinadas estadísticas, tales como:
           1. Tiempo medio de espera para asignar un box.
           2. Tiempo medio de reparación de las averías.
           3. Tiempo medio de generación de la cuenta.
           4. Tiempo medio de preparación para que quede el box libre.
     Todas estas estadísticas se pueden generar por talleres, o por ciudad.

 **4. Cambiar estados de un box**

     El box puede estar en alguno de los siguientes estados:
          • Libre: si nadie la ha reservado.
          • Reservada: si alguien ha hecho una reserva.
          • Ocupada: cuando los mecánicos están usando el box.
          • Pidiendo: Si el mecánico está elaborando una lista de repuesto que se necesita.
          • En espera de respuesta: si los mecánicos están esperando los repuestos necesarios.
          • Servidos: si los mecánicos están reemplazando las piezas que han pedido.
          • Esperando la cuenta: si los clientes están satisfechos con la reparación y han pedido la cuenta.
          • Pagando: si los clientes ya tienen la cuenta en el box.
          • En Preparación: cuando los clientes se han retirado del box, y los mecánicos están
          preparando para que vuelva a estar libre.

 **5. Imprimir cuenta**

     El mecánico solicita al sistema que imprima la cuenta que consistirá en todas las piezas reemplazadas y la mano de 
     obra que se han empleado.

 **6. Gestionar inventario.**

     En Almacén se realiza una previsión de las piezas que más se cambian; como se suele saber a priori las piezas que 
     suele tener cada reparación, y en función de la previsión realizada, se aprovisiona el almacén y se actualiza la base 
     de datos de almacén con las cantidades necesarias de las piezas que se suelen usar en cada reparación.
     Desde los boxes se actualiza el almacén de piezas disponibles (stock) cada vez que se procede a la reparación de un 
     coche.

 **7. Gestión de tiempo dedicado a un box.**
    
     Cuando el mecánico entra en un box, debe seleccionar el número de box en el dispositivo, y automáticamente se guarda 
     la hora en la que empieza a dedicarle atención a los clientes en cada uno de los estados.

 **8. Introducir lista de piezas de recambio**

     Los mecánicos evalúan la avería y generan una lista con las piezas de recambio que pueden necesitar para proceder a la 
     reparación; cada lista consiste en un conjunto de códigos que codifican las piezas que deben cambiarse.

 **9. Mostrar disponibilidad de piezas de recambio**

     El mecánico tendrá a su disposición información sobre la disponibilidad de cada una de las piezas compatibles que se 
     podrían utilizar en la reparación, para dado el caso, aconsejar oportunamente a los clientes.

 **10. Enviar petición de aviso para traer piezas**

     Cuando las reservas de una determinada pieza de recambio caen por debajo de un determinado umbral de calidad, el 
     sistema lanza una alarma a almacén para que aprovisione más piezas.