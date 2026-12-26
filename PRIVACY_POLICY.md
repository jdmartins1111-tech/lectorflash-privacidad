# Política de Privacidad - LectorFlash

**Última actualización:** 25 de diciembre de 2026

LectorFlash ("la app") respeta la privacidad de sus usuarios. Esta política explica qué datos se procesan, cómo se usan y qué opciones tiene el usuario.

## 1. Alcance

Esta política aplica a la app LectorFlash para Android y a sus funciones asociadas, incluyendo lectura local, importación de documentos, anuncios, suscripciones Premium, funciones opcionales de Google Sign-In y sincronización, cuando estén disponibles o habilitadas.

## 2. Datos que la app puede procesar

### 2.1 Lectura y documentos locales
LectorFlash puede procesar texto que el usuario introduce o documentos que importa (TXT, PDF, EPUB, DOCX) para mostrarlos, leerlos y calcular progreso.

Estos datos se procesan principalmente en el dispositivo del usuario. LectorFlash no vende ni publica automáticamente el contenido importado por el usuario.

### 2.2 Progreso y preferencias
La app guarda datos locales como:
- progreso de lectura;
- documentos recientes;
- configuración de lectura (velocidad, temas, preferencias de voz);
- biblioteca seleccionada;
- estado de suscripción Premium cuando corresponde.

Estos datos se almacenan en el almacenamiento local del dispositivo o en mecanismos proporcionados por el sistema operativo, y pueden eliminarse al desinstalar la app o limpiar los datos de la app.

### 2.3 Claves o credenciales ingresadas por el usuario
Si el usuario habilita funciones opcionales basadas en IA y proporciona una clave de API de Gemini, esa clave se mantiene únicamente en almacenamiento temporal de sesión (`sessionStorage`) y se envía mediante cabecera segura (`x-goog-api-key`) solo cuando el usuario solicita generar un resumen. Para crear el resumen se envía a Google Gemini el texto necesario del documento. No se guarda de forma permanente en disco ni en servidores de LectorFlash. No envíes información confidencial o sensible en los textos que proceses con IA.

### 2.4 YouTube
Cuando el usuario solicita leer la transcripción de un video de YouTube, la app puede enviar la URL o ID del video a un servicio que obtiene la transcripción y metadatos del video. Los metadatos pueden incluir título, autor y miniatura. La app no recopila datos personales del usuario a través de YouTube; el usuario debe revisar las políticas de YouTube y Google.

### 2.5 Traducción
Si el usuario solicita traducir texto dentro de la app, los fragmentos de texto y el par de idiomas seleccionados se envían a servicios externos de traducción, que pueden incluir Google Translate y MyMemory. MyMemory puede almacenar a largo plazo los segmentos de texto enviados, según sus propios términos. No envíes información confidencial, sensible o personal para traducir.

### 2.6 Compras y suscripciones
Las suscripciones Premium se procesan a través de Google Play Billing. LectorFlash no recibe ni almacena datos de pago completos como tarjetas de crédito. Google Play puede procesar y almacenar información de facturación según sus propias políticas.

En la versión actual para Android, la verificación de suscripción (`lectorflash_premium`) se realiza directamente en el dispositivo mediante Google Play Billing sin enviar el token de compra a un servidor externo.

### 2.7 Anuncios
La versión gratuita puede mostrar anuncios mediante Google AdMob. AdMob puede recopilar y procesar datos, incluyendo identificadores de dispositivo, datos de uso, información técnica y métricas publicitarias, según las políticas de Google.

LectorFlash muestra opciones de consentimiento cuando corresponda, especialmente en EEA, Reino Unido y Suiza, mediante Google User Messaging Platform (UMP). Cuando aplica, el usuario puede reabrir y modificar sus preferencias en cualquier momento desde **Configuración > Preferencias de privacidad de anuncios**.

### 2.8 Sincronización opcional con Google
Si se habilita y el usuario inicia sesión con Google, LectorFlash puede sincronizar datos de lectura, progreso, memoria de lectura y temas personales con servicios de almacenamiento asociados a la cuenta del usuario, únicamente para usuarios Premium.

La sincronización es opcional y requiere acción explícita del usuario. Google puede procesar datos conforme a sus propias políticas.

## 3. Cómo se usan los datos

Los datos se usan para:
- mostrar y reproducir texto;
- calcular progreso y preferencias;
- habilitar funciones Premium;
- validar suscripciones;
- mostrar anuncios en la versión gratuita;
- mejorar la experiencia de lectura;
- proporcionar resúmenes o transcripciones cuando el usuario lo solicita;
- sincronizar datos si el usuario lo autoriza.

## 4. Compartición de datos

LectorFlash no vende datos personales.

Los datos pueden compartirse con terceros solo cuando sea necesario para operar la app:
- Google Play para billing y distribución;
- Google AdMob para anuncios;
- YouTube/Google para transcripciones solicitadas por el usuario;
- Gemini/Google si el usuario usa resúmenes con IA;
- Google Play Billing directamente en el dispositivo para verificar suscripciones activas.

También puede compartirse información cuando sea requerido por ley.

## 5. Servicios de terceros

LectorFlash utiliza o puede utilizar servicios de Google:
- Google Play (facturación y distribución)
- Google AdMob (anuncios)
- Google User Messaging Platform (consentimiento)
- YouTube services (transcripciones)
- Google Cloud / Gemini (resúmenes, si se usa por el usuario)
- Google Sign-In y almacenamiento en nube (sincronización opcional, aún puede estar en preparación)
- MyMemory (traducciones solicitadas por el usuario)

Cada servicio de terceros maneja datos conforme a sus propias políticas.

## 6. Almacenamiento y duración

La mayoría de los datos de usuario se guardan localmente en el dispositivo. Cuando se usen servicios externos, esos servicios determinarán sus propias políticas de retención.

El usuario puede eliminar datos locales:
- limpiando los datos de la app;
- desinstalando la app;
- eliminando documentos importados de la app cuando la función esté disponible.

Las compras y suscripciones son administradas por Google Play y no se eliminan automáticamente por la app.

## 7. Seguridad

LectorFlash toma medidas razonables para proteger los datos locales. Sin embargo, ningún sistema es completamente seguro. Se recomienda proteger el dispositivo con contraseña y no compartir credenciales de API.

## 8. Menores

LectorFlash no está dirigida a menores de 13 años. Si un usuario cree que un menor proporcionó datos, puede contactar al desarrollador para revisar el caso.

## 9. Derechos del usuario

El desarrollador no recopila ni almacena datos personales de los usuarios en servidores propios y no ofrece cuentas de usuario, por lo que no es necesario enviar solicitudes de eliminación de datos al desarrollador. Los datos locales (documentos importados, progreso y preferencias) están únicamente en el dispositivo y el usuario puede eliminarlos en cualquier momento desde la propia app, borrando los datos de la app en los ajustes de Android o desinstalándola. Los datos procesados por terceros (por ejemplo, Google AdMob, Google Play, MyMemory o Google Gemini cuando el usuario utiliza esas funciones) se gestionan directamente con cada proveedor conforme a sus políticas y mecanismos de control. Para preguntas generales sobre esta política, puedes escribir al correo de contacto de la sección 11.

## 10. Cambios a esta política

Esta política puede actualizarse. La versión más reciente debe publicarse con la app o en la URL indicada en Play Console. El uso continuado de la app implica la aceptación de la política vigente.

## 11. Contacto

Para preguntas sobre privacidad, soporte o solicitudes relacionadas con tus datos, puedes contactar al desarrollador responsable:

- **Desarrollador:** Juan David Martin Salgado
- **Correo electrónico:** jdmartins1111@gmail.com
- **Aplicación:** LectorFlash (`com.lectorflash.app`)
