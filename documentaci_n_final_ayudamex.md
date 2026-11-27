# Ayudamex

**Equipo:** 7 Sistemas  
**Campus:** Toluca  
**Repositorio:** [https://github.com/pabloguioro-commits/ayudamex](https://github.com/pabloguioro-commits/ayudamex)  
**Paquete móvil:** `ayudamex_app` (`app-release.apk`)

---

## 1. Resumen ejecutivo

**Ayudamex** es una aplicación móvil desarrollada en Flutter y Python/FastAPI diseñada para reducir la brecha informativa que enfrentan los adultos mayores —incluyendo personas migrantes y en comunidades con baja conectividad— al gestionar trámites legales orientados a su bienestar. La plataforma centraliza orientación jurídica verificada, georreferencia dependencias cercanas y conecta con un directorio filtrado de abogados locales según la zona del usuario. Su innovación radica en integrar **Google Gemini** mediante una API REST de baja latencia que traduce tecnicismos legales a un lenguaje claro y cercano, manteniendo tolerancia a fallos de red y un flujo de acceso simplificado sin barreras técnicas.

---

## 2. Boceto y concepto

### El problema
Las personas adultas mayores —especialmente aquellas en situación de vulnerabilidad, migrantes o residentes en zonas con baja conectividad y recursos limitados— sufren una marcada brecha informativa y digital. La complejidad de los términos jurídicos, la dispersión de los datos oficiales y la dificultad para identificar oficinas gubernamentales o asesoría legal cercana obstaculizan el ejercicio de sus derechos y el acceso a trámites fundamentales para su bienestar.

### Propuesta de solución
**Ayudamex** ofrece una aplicación móvil centralizada, accesible y resiliente ante fallos de conexión que acompaña al usuario de principio a fin:
* **Acceso inmediato y personalizado:** Registro ligero mediante nombre del usuario para adaptar el saludo y las recomendaciones sin formularios complejos.
* **Asistencia legal con IA:** Mediante Google Gemini, el usuario redacta sus dudas legales con sus propias palabras y recibe explicaciones paso a paso en lenguaje sencillo.
* **Georreferenciación y directorio local:** Identifica la zona del usuario para mostrar dependencias públicas cercanas y un directorio de abogados locales con domicilio verificado.
* **Tolerancia a desconexiones:** Manejo controlado de errores de red y persistencia local para evitar cierres inesperados ante caídas intermitentes de internet.

### Alineación con los Objetivos de Desarrollo Sostenible (ODS)
* **ODS 10 (Reducción de las desigualdades):** Promueve la inclusión social y jurídica de adultos mayores, personas migrantes y comunidades con baja conectividad al democratizar el acceso a información legal comprensible y asesoría profesional cercana, eliminando barreras tecnológicas y lingüísticas.
* **ODS 11 (Ciudades y comunidades sostenibles):** Facilita el acceso equitativo a servicios públicos y de justicia dentro de la comunidad local mediante la georreferenciación precisa de dependencias y profesionales por zona, reduciendo traslados innecesarios y fortaleciendo el tejido comunitario.

---

## 3. Documentación funcional

A continuación se describen las capacidades y atributos principales implementados en el sistema:

* **Pantalla de bienvenida y perfilamiento rápido:** Permite al usuario ingresar su nombre en una interfaz limpia y de alto contraste para iniciar su sesión personalizada de forma inmediata.
* **Consultor jurídico impulsado por Google Gemini:** Procesa preguntas abiertas en lenguaje natural (por ejemplo, trámites de pensión, testamentos o figuras legales como albacea) y devuelve respuestas estructuradas en español claro y libre de tecnicismos.
* **Traducción y simplificación de términos legales:** Transforma conceptos jurídicos complejos en explicaciones cotidianas y accionables para adultos mayores.
* **Georreferenciación y directorio por zona:** Filtra y despliega dependencias gubernamentales y abogados locales cercanos según la ubicación o zona confirmada por el usuario.
* **Acceso directo a agendamiento de citas:** Facilita la visualización de opciones de atención presencial y la solicitud de citas con profesionales o dependencias locales.
* **Usabilidad e interfaz adaptativa:** Tipografía legible, botones amplios y navegación directa pensada para personas con poca experiencia digital.
* **Alto rendimiento:** Comunicación asíncrona mediante peticiones HTTP/JSON optimizadas entre el cliente móvil y el servidor FastAPI.
* **Tolerancia a fallos y manejo de conectividad:** Detección controlada de pérdida de conexión (mostrando avisos claros sin colapsar la aplicación) y soporte para operar tanto en redes locales como en entornos de baja conectividad.
* **Protección y seguridad de datos:** Validación de esquemas de entrada y salida en el servidor y resguardo de los registros de consulta y usuarios.
* **Compatibilidad multiplataforma:** Compilada de forma nativa para dispositivos móviles Android (`app-release.apk`) y compatible con ejecución de escritorio en Windows durante pruebas.

---

## 4. Documentación técnica

### Stack tecnológico
* **Frontend / Aplicación Móvil:** Flutter & Dart (`ayudamex_app`), utilizando `package:http` para el consumo de servicios REST y compilada con Android SDK / Gradle / NDK (`app-release.apk`).
* **Backend / API REST:** Python con **FastAPI** y servidor ASGI **Uvicorn** (`--host 0.0.0.0`, puerto `8000`).
* **Base de datos:** **SQLite** para el almacenamiento ligero y rápido de registros, consultas y catálogos locales.
* **Inteligencia Artificial:** **Google Gemini API** integrada en el backend para el procesamiento de lenguaje natural y simplificación jurídica.
* **Ecosistema y control de versiones:** Google Workspace (Drive para distribución de compilaciones, Docs/Sheets/Slides), Visual Studio Code, Android Studio y GitHub.

### Arquitectura general
El sistema opera bajo una arquitectura cliente-servidor desacoplada mediante API REST sobre HTTP/JSON:

1. **Capa de presentación (`ayudamex_app` - Flutter/Android):**
   * Gestiona la interfaz de usuario (`lib/main.dart`) y la capa de comunicación de red (`lib/services/api_service.dart`).
   * Configurada con permisos de red en `AndroidManifest.xml` (`android.permission.INTERNET` y `android:usesCleartextTraffic="true"`) para permitir comunicación fluida con el servidor backend en entornos de prueba local y producción.
   * Captura excepciones de red (`SocketException` / timeouts) para informar al usuario de manera amigable sin interrumpir la ejecución.
2. **Capa de servicios y procesamiento (`mi-api/main.py` - Python / FastAPI):**
   * Expone los *endpoints* REST que reciben el nombre del usuario, su consulta legal y parámetros de ubicación.
   * Valida los datos mediante modelos Pydantic, gestiona la persistencia en **SQLite** y orquesta las peticiones hacia la API de Google Gemini.
3. **Capa de inteligencia artificial (Google Gemini API):**
   * Recibe el contexto de la consulta legal junto con las instrucciones de simplificación de lenguaje (*prompt engineering*) y devuelve una orientación clara, empática y estructurada al backend para su entrega inmediata a la app móvil.

### Flujo de integración de Google Gemini
1. **Captura de consulta:** El usuario escribe su pregunta en la pantalla principal de `ayudamex_app` y presiona **Preguntar ahora**.
2. **Petición REST:** El servicio `api_service.dart` envía una solicitud HTTP `POST` en formato JSON hacia el servidor FastAPI (`baseUrl`).
3. **Procesamiento y simplificación:** FastAPI envía la consulta a **Google Gemini**, aplicando reglas para traducir términos legales complejos a un lenguaje accesible para adultos mayores.
4. **Respuesta en pantalla:** La respuesta generada regresa en formato JSON a la aplicación Flutter y se despliega en el panel de resultados con formato legible.

---

## 5. Manual de usuario

Esta guía explica cómo instalar y utilizar **Ayudamex** en un teléfono Android.

### Paso 1: Instalación de la aplicación (APK)
1. Descarga el archivo instalador **`app-release.apk`** desde el enlace oficial de distribución en Google Drive del proyecto.
2. En tu teléfono Android, abre la carpeta **Descargas** (o toca la notificación de descarga completada) y selecciona **`app-release.apk`**.
3. Si el teléfono solicita autorización para instalar aplicaciones desde el navegador o gestor de archivos, toca **Configuración > Permitir desde esta fuente** y confirma presionando **Instalar** (o **Instalar de todas formas** si aparece el aviso de verificación estándar).
4. Una vez finalizada la instalación, toca **Abrir** o busca el ícono de **Ayudamex** en tu pantalla de inicio.

### Paso 2: Acceso inicial
1. Al abrir **Ayudamex**, verás la pantalla de bienvenida.
2. Toca el campo de texto, escribe tu **nombre** y presiona el botón **Entrar a Ayudamex**.
3. Si la aplicación solicita permisos de ubicación para mostrarte atención cercana, toca **Permitir**.

### Paso 3: Cómo realizar una consulta legal
1. En la pantalla principal, ubica el recuadro de consulta.
2. Escribe tu duda legal con tus propias palabras (por ejemplo: *"¿Qué es una albacea?"* o *"¿Qué documentos necesito para tramitar mi pensión?"*).
3. Presiona el botón **Preguntar ahora**.
4. En unos instantes, **Ayudamex** mostrará en el cuadro inferior una explicación clara, ordenada y sin palabras complicadas.

### Paso 4: Consultar dependencias, abogados y citas
1. Utiliza las opciones de atención cercana para visualizar las oficinas gubernamentales y abogados locales disponibles según tu zona.
2. Revisa los datos de contacto o ubicación para programar tu visita o cita presencial.

### ¿Qué pasa si falla la conexión a internet?
Si tu teléfono pierde señal temporalmente o no logra comunicarse con el servidor, la aplicación mostrará un aviso claro de **"Sin conexión a internet"** sin cerrarse ni borrar lo que escribiste, permitiéndote volver a intentarlo en cuanto recuperes la señal.

---

## 6. Accesibilidad e impacto

### Diseño inclusivo y accesibilidad
**Ayudamex** fue diseñada eliminando las barreras habituales de las plataformas jurídicas y gubernamentales:
* **Claridad cognitiva y lingüística:** La traducción automática de jerga legal a lenguaje cotidiano mediante Google Gemini evita la confusión y el abandono de trámites en personas adultas mayores.
* **Onboarding sin fricciones:** Elimina registros largos con contraseñas complejas, permitiendo entrar únicamente con el nombre del usuario.
* **Optimización para dispositivos Android accesibles:** Su arquitectura ligera en Flutter y SQLite garantiza un funcionamiento fluido en teléfonos Android de gama básica o intermedia, incluso en zonas con conectividad intermitente.

### Impacto esperado
* **Empoderamiento jurídico:** Reducir la dependencia de terceros o intermediarios informales para que los adultos mayores conozcan y ejerzan sus derechos con autonomía y seguridad.
* **Ahorro de tiempo y traslados:** Orientar al usuario desde su teléfono sobre qué requisitos necesita y a qué oficina o abogado acudir antes de salir de casa.
* **Atención oportuna y digna:** Acercar orientación legal comprensible y confiable a poblaciones históricamente desatendidas, como adultos mayores migrantes y habitantes de comunidades rurales o periféricas.