# Guías de voz para grabar — GCP Storybook

Graba cada archivo como `XX-nombre.mp3` (o .wav).
El storybook los reproducirá automáticamente al entrar a cada slide.

---

## 00-portada.mp3
Bienvenido a Google Cloud Overview. Un recorrido visual e interactivo por los fundamentos de Google Cloud Platform. Doce capítulos con voz narrada, efectos y modo presentación. Comienza tu viaje por el mundo del cloud computing.

---

## 01-el-mundo-cloud.mp3
Capítulo 1: El Mundo Cloud. Google Cloud es el conjunto de servicios cloud que corre sobre la misma infraestructura que Google usa para Search, YouTube, Gmail y Maps. Accedes a recursos físicos y virtuales bajo demanda: cómputo, almacenamiento, redes y bases de datos, todo desde centros de datos alrededor del mundo. El cloud computing te permite escalar globalmente, pagar solo por lo que usas y enfocarte en tu producto, no en el hardware.

---

## 02-regiones-y-zonas.mp3
Capítulo 2: Recursos Físicos y Virtuales. Google Cloud combina recursos físicos, como servidores, discos y fibra, con recursos virtuales, como máquinas virtuales y redes definidas por software, en centros de datos mundiales. Cada ubicación es una región. Actualmente hay 40 regiones en África, Asia, Australia, Europa, Norteamérica, Sudamérica y Oriente Medio. Cada región contiene zonas aisladas entre sí. Esto da redundancia ante fallos y menor latencia para los usuarios finales.

---

## 03-alcance-global-regional-zonal.mp3
Capítulo 3: Global, Regional y Zonal. Los recursos en Google Cloud se clasifican por su alcance. Global: accesibles desde cualquier región y zona, como imágenes de disco, redes VPC y firewalls. Regional: acotados a una región específica, como direcciones IP externas estáticas. Zonal: existen dentro de una zona particular, como instancias de VM, discos persistentes y tipos de máquina.

---

## 04-proyectos.mp3
Capítulo 4: Proyectos, la Unidad Organizativa. Todo recurso en Google Cloud pertenece a un proyecto. Es la entidad organizativa fundamental con configuraciones, permisos y metadatos. Cada proyecto tiene tres identificadores: el nombre, que lo eliges tú; el ID, único global que creas tú o Google Cloud; y el número, asignado por Google Cloud. Los proyectos actúan como espacio de nombres: los recursos dentro de un proyecto deben tener nombres únicos, pero puedes reutilizar nombres entre proyectos.

---

## 05-3-formas-de-interactuar.mp3
Capítulo 5: Tres Formas de Interactuar. Google Cloud te ofrece tres formas de gestionar servicios y recursos. Primero: la consola web, una interfaz gráfica para navegar y gestionar proyectos visualmente. Segundo: la línea de comandos con gcloud, una terminal potente que puedes instalar o usar desde Cloud Shell en el navegador sin instalar nada. Tercero: las bibliotecas cliente, APIs para Node.js, Python, Go, Java y más, para integración directa desde tu código.

---

## 06-cuenta-gratuita-300.mp3
Capítulo 6: Cuenta Gratuita de 300 Dólares. Google Cloud ofrece 300 dólares en crédito gratuito para nuevos clientes, válido por 90 días. Sin costo hasta que decidas actualizar. Más de 20 productos tienen nivel gratuito perpetuo, como Compute Engine con una máquina virtual f1-micro al mes, Cloud Storage con 5 gigabytes, y BigQuery con un terabyte al mes. Usa la calculadora de precios para estimar costos antes de desplegar. El modelo es de pago por segundo, solo por lo que usas.

---

## 07-como-registrarse.mp3
Capítulo 7: Cómo Registrarse. Paso uno: ve a console.cloud.google.com/freetrial. Paso dos: inicia sesión con tu cuenta de Google, cualquier cuenta Gmail funciona. Paso tres: completa tu perfil con país, nombre y dirección. Paso cuatro: agrega una tarjeta de crédito o débito para verificar tu identidad. No te cobrarán hasta que actives la facturación después de los 90 días o superes el crédito de 300 dólares. Aceptan tarjetas prepagas en la mayoría de países.

---

## 08-alertas-de-presupuesto.mp3
Capítulo 8: Alertas de Presupuesto. Configura alertas de presupuesto para recibir notificaciones antes de superar tu límite de gasto. Ve a Billing, luego Budgets y crea un nuevo presupuesto. Define un monto, por ejemplo 5 dólares. Configura alertas en 50, 90 y 100 por ciento. Recibirás correos electrónicos y notificaciones en la consola. Esto te permite controlar costos y evitar sorpresas. Las alertas detectan tendencias de gasto basadas en el uso actual proyectado.

---

## 09-desactivar-facturacion.mp3
Capítulo 9: Desactivar Facturación. Si quieres evitar cargos después del free trial, tienes tres opciones. Opción uno: cerrar el proyecto completo, esto elimina todo y es irreversible pero es lo más seguro. Opción dos: eliminar recursos manualmente, borras máquinas virtuales, storage y demás, el proyecto queda vacío pero activo. Opción tres: desactivar facturación, solo funciona si no hay recursos activos. Recomendado: cierra el proyecto desde IAM y Settings con la opción Shut Down, así no olvidas ningún recurso.

---

## 10-cloud-shell.mp3
Capítulo 10: Cloud Shell. Cloud Shell es una terminal en el navegador con gcloud preinstalado. No necesitas instalar nada en tu computadora. Incluye una máquina virtual temporal de Compute Engine, un editor de código integrado, 5 gigabytes de disco persistente, la línea de comandos de gcloud, soporte para Python, Node.js, Go, Java, Ruby y .NET, vista previa web y autorización automática. Ábrelo desde la consola de Google Cloud, el ícono de terminal en la barra superior.

---

## 11-cierre.mp3
¡Felicidades! Has completado el recorrido por los fundamentos de Google Cloud. En este viaje aprendiste qué es Google Cloud y su infraestructura global, regiones, zonas y alcance de recursos, proyectos como unidad organizativa, las tres formas de interactuar con Google Cloud, el free trial de 300 dólares y cómo registrarse, alertas de presupuesto y cómo evitar cargos, y Cloud Shell con comandos básicos. Tu próximo paso: activa tu free trial en console.cloud.google.com/freetrial.
