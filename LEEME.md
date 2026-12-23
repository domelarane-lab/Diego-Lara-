# Nexo: guía de instalación

Nexo es una web. Se instala **una sola vez en un servidor**, y desde ahí jefes y empleados la abren con un enlace, sin descargar nada.

## 1. Este paquete es para internet

Sirve para subir la app a un servidor. Para probarla en tu computadora usa el otro zip, el que trae INICIAR.bat.

No sirve en un hosting de solo archivos (por ejemplo, la subida por arrastre de Cloudflare Pages): ahí no se pueden crear cuentas ni iniciar sesión.

## 2. Ponerla en internet

Necesita un servidor que esté siempre encendido y con disco permanente. El zip trae la configuración para Render (`render.yaml`) y también un `Dockerfile` para cualquier otro servidor.

**Con Render** (precios consultados en diciembre de 2026: plan Starter de 7 USD al mes, más 0,25 USD por GB de disco):

1. Crea un repositorio **privado** en GitHub y sube **el contenido de esta carpeta**, de modo que `package.json` y `render.yaml` queden a la vista al abrir el repositorio. No subas `node_modules`, `datos` ni `.env`.
2. En https://render.com entra a New > Blueprint y elige ese repositorio.
3. Render te pedirá los valores marcados como secretos. Puedes dejarlos vacíos y llenarlos después.
4. Al terminar, Render te da una dirección `https://...onrender.com`. Ese es el enlace de tu app.

No uses el plan gratuito: no guarda los datos y bloquea el envío de correos.

**Si usas tu propio dominio**, escribe la dirección completa en `URL_PUBLICA`. De ahí salen los enlaces de las invitaciones. Debe empezar con `https`, o el micrófono no funcionará.

## 3. Conectar el Gmail de Nexo

Usa una cuenta nueva solo para Nexo, no la del jefe.

1. En esa cuenta activa la verificación en dos pasos: https://myaccount.google.com/security
2. Crea una contraseña de aplicación: https://myaccount.google.com/apppasswords
3. Escribe el correo en `GMAIL_USUARIO` y la contraseña de 16 letras en `GMAIL_CLAVE_APP`.

Si alguien responde un correo enviado por un jefe, la respuesta le llega a ese jefe. Gmail limita los envíos diarios de cada cuenta; por eso `LIMITE_ENVIOS_DIA` frena a cada empresa en 100.

## 4. Conectar la inteligencia artificial

Sin este paso Nexo ya habla, entiende las órdenes comunes y reutiliza tus respuestas anteriores. Con este paso conversa con libertad, redacta según cada mensaje y analiza la empresa a fondo.

1. Crea una clave en https://platform.claude.com y carga saldo. Se paga por uso.
2. Escríbela en `ANTHROPIC_API_KEY`.

Todas las empresas que se registren usan **tu** clave. `IA_LIMITE_DIA` pone un máximo por empresa (200 usos al día). Si quieres decidir quién puede registrarse, define `CODIGO_REGISTRO`: solo quien tenga ese código podrá crear una empresa.

Al activarla, el texto de las tareas y de los chats que Nexo analiza se envía a ese servicio. Infórmalo a tu equipo y a tus clientes en tu política de privacidad.

## 5. WhatsApp

Son dos números distintos:

| Número | Para qué | Quién lo conecta |
|---|---|---|
| **De Nexo** | Recordatorios y avisos al equipo | Tú, una sola vez, en el servidor |
| **De la empresa** | Leer y contestar a los clientes | Cada jefe, en Ajustes |

### El número de Nexo

1. En https://developers.facebook.com crea una app de tipo Business y agrega WhatsApp. Registra un número que no esté usando WhatsApp.
2. Crea un usuario del sistema con permisos `whatsapp_business_messaging` y `whatsapp_business_management`, y genera un token permanente.
3. En el administrador de WhatsApp crea una plantilla llamada `nexo_aviso`, categoría Utilidad, idioma Español (`es`), con este texto exacto:

   > Hola {{1}}, soy Nexo, el asistente de {{2}}. Tienes este aviso: {{3}}. Puedes ver el detalle en la app.

4. Cuando Meta la apruebe, escribe el identificador del número en `NEXO_WHATSAPP_ID` y el token en `NEXO_WHATSAPP_TOKEN`.

Cada empleado elige en su perfil si quiere recibir WhatsApp.

### El número de la empresa

1. El número debe estar en WhatsApp Business Platform. **Antes de registrarlo, decide esto:** si lo pasas directamente a la plataforma, deja de funcionar en la aplicación del celular. Para usarlo en los dos sitios hay que conectarlo mediante un proveedor autorizado por Meta, con la opción llamada coexistencia.
2. En Ajustes > WhatsApp de la empresa, escribe el identificador del número, el token y la clave secreta de la app de Meta.
3. Copia la dirección del webhook y el código de verificación en Meta > WhatsApp > Configuración, y suscribe el campo `messages`. Con coexistencia, suscribe también `smb_message_echoes`: así Nexo aprende de lo que contestas desde el celular.

Reglas de WhatsApp que la app respeta: solo se puede responder libremente durante las 24 horas siguientes al último mensaje del cliente, y los mensajes que inicia Nexo usan la plantilla aprobada. Meta cobra según sus tarifas.

## 6. Salir del modo de prueba

Cuando Gmail y WhatsApp estén listos, pon `MODO_PRUEBA=0` y reinicia. Al arrancar, el servidor muestra qué está conectado. Antes de entregar la app, haz esta prueba real:

- [ ] Invita a un correo tuyo y entra como empleado desde el celular.
- [ ] Asígnale una tarea y confirma que llega el correo.
- [ ] Activa WhatsApp en su perfil, asígnale otra tarea y confirma que llega.
- [ ] Escribe al WhatsApp de la empresa desde otro teléfono, aprueba la respuesta y confirma que llega.
- [ ] Habla con Nexo desde el celular y la computadora.

## Cómo aprende y qué puede enviar

- Nexo **nunca envía por su cuenta** un mensaje a un cliente ni uno dictado por el jefe. Lo prepara, lo lee y espera un "sí" claro o el botón Enviar. Si la propuesta cambia entretanto, vuelve a leerla.
- Lo único automático son los avisos de la propia app al equipo: tarea nueva, repaso del día, una hora antes y recordatorios. El repaso y el aviso de una hora antes se apagan en Ajustes.
- Aprende cuando corriges una propuesta, escribes tú la respuesta o contestas desde el celular (con coexistencia). No aprende de sus propios textos.

## Voz

Usa el dictado y las voces del navegador: funciona en Chrome, Edge y Safari. Firefox lee en voz alta, pero no permite dictar. En iPhone toca primero la pantalla. Nexo escucha solo con la app abierta y después de tocar el micrófono.

## Copias de seguridad

Todo está en la carpeta `datos` (en Render, `/var/data`). Apaga la app y copia la carpeta completa. Incluye `clave.key`, que descifra los accesos de WhatsApp: guárdala en un lugar seguro. Si usas `CLAVE_SECRETA`, no la cambies después.

## Si algo falla

| Qué ves | Qué hacer |
|---|---|
| "Falta encender el servidor de Nexo" | Abriste solo la página, o está en un hosting de archivos. Usa INICIAR.bat o un servidor con Node.js. |
| "Nexo no responde" | Se cerró la ventana negra. Abre INICIAR.bat otra vez. |
| "El navegador no guardó la sesión" | Permite las cookies del sitio o ábrelo en una pestaña normal. |
| La cuenta desaparece en internet | El servidor no tiene disco permanente. Revisa el paso 2. |
| "Gmail rechazó la cuenta de Nexo" | Usa la contraseña de aplicación, no la normal. |
| Los correos no salen en el servidor | Tu proveedor bloquea el puerto 465. En Render, usa un plan pagado. |
| "El micrófono está bloqueado" | Permítelo en el candado junto a la dirección. |
| Meta no verifica el webhook | La dirección debe ser `https` y estar ya en internet. |
| La invitación abre `localhost` | Falta `URL_PUBLICA`. |

Para repetir las pruebas automáticas: `npm install` y `npm test`.
