# Coppel Nexus 🚀

**Coppel Nexus** es una aplicación móvil multiplataforma (iOS y Android) diseñada especialmente para los colaboradores de **Coppel**. Su objetivo principal es actuar como un puente de apoyo para microemprendedores locales, permitiendo a los colaboradores referir negocios que requieran financiamiento y capacitación, realizar un diagnóstico inicial, dar seguimiento a su desarrollo educativo y obtener recompensas canjeables.

---

## 📌 Tabla de Contenidos
1. [Propósito del Proyecto](#-propósito-del-proyecto)
2. [Flujos y Funcionalidades Clave](#-flujos-y-funcionalidades-clave)
3. [Arquitectura y Estructura de Navegación](#-arquitectura-y-estructura-de-navegación)
4. [Pila Tecnológica](#-pila-tecnológica)
5. [Sistema de Diseño y Colores](#-sistema-de-diseño-y-colores)
6. [Flujo de Trabajo (Diagrama)](#-flujo-de-trabajo-diagrama)

---

## 🎯 Propósito del Proyecto

El proyecto busca incentivar y empoderar a los colaboradores de Coppel para que identifiquen y postulen a microempresarios de sus comunidades. A través de la aplicación:
1. **El Colaborador:** Registra la información del microempresario, realiza una entrevista diagnóstica rápida y le da seguimiento a sus capacitaciones. A cambio, acumula **llaves (puntos)** que puede canjear por recompensas físicas o incentivos en un catálogo integrado.
2. **El Microempresario:** Recibe asesoría, acceso a financiamiento adaptado y un programa de formación educativa compuesto por lecciones y webinars para impulsar su negocio.

---

## 🛠️ Flujos y Funcionalidades Clave

### 1. Autenticación e Inicio de Sesión (`(auth)`)
*   **Pantalla de Bienvenida (Splash):** Muestra el logo corporativo de Coppel con una animación de carga rápida.
*   **Inicio de Sesión (`login.tsx`):** Autenticación mediante **Número de Colaborador** y **Contraseña**. Cuenta con validaciones estrictas (solo números para el colaborador, patrones complejos de seguridad para contraseña), botón de visibilidad de contraseña y la opción de "Recordar sesión".

### 2. Tablero Principal (`(main)/home.tsx`)
*   **Vista de Mapa (`MapPreview`):** Integra una vista previa interactiva del mapa local para que el colaborador visualice negocios referidos en su zona geográfica.
*   **Notificaciones Emergentes Dinámicas:**
    *   *WelcomePopUp:* Saludo al colaborador mostrando su información y puntos acumulados.
    *   *RewardPopUp:* Notificación que avisa cuando un microempresario referido ha completado un hito (por ejemplo, terminar cursos) y otorga llaves de recompensa al colaborador.

### 3. Registro y Referencia de Microempresarios (`microentrepreneurRegistry.tsx`)
Un asistente interactivo estructurado en **4 pasos** con un indicador de progreso (`StepProgress`):
*   **Paso 1: Propietario:** Formulario de datos personales (nombre completo, teléfono de contacto y correo electrónico).
*   **Paso 2: Negocio:** Datos comerciales (nombre comercial, tipo de actividad/giro) y carga/captura de una fotografía del local comercial.
*   **Paso 3: Ubicación:** Geolocalización mediante mapa integrado (`MapPicker`), código postal, dirección exacta (calle, número, colonia, municipio, estado) y referencias de ubicación.
*   **Paso 4: Entrevista / Diagnóstico:** El colaborador recopila información crítica para evaluar la elegibilidad al financiamiento. Admite dos modalidades dinámicas:
    *   *Audio:* Grabación de la entrevista por voz directa en la aplicación (`AudioRecorder`).
    *   *Formulario escrito:* Un cuestionario rápido sobre nivel de interés, destino del financiamiento, historial de créditos y antigüedad del negocio.
*   **Modales de Confirmación:** Validación doble antes de salir del formulario (para evitar pérdidas de progreso) o al realizar el envío final.

### 4. Seguimiento de Progreso (`(main)/progress.tsx`)
Permite al colaborador supervisar el avance de las empresas asociadas dividiéndose en dos pestañas principales:
*   **Pestaña de Rendimiento (Performance):** Muestra un listado de los microempresarios y su avance en el programa formativo (porcentaje de lecciones y webinars completados).
*   **Pestaña de Referencias (Referrals):** Listado completo con filtros inteligentes (Todas, Aprobadas, Pendientes) y buscador por nombre. Muestra el estado del trámite y el número de llaves ganadas por cada referencia.
*   **Detalle de Seguimiento (`detail.tsx`):** Vista extendida de cada microempresario que resume KPIs de avance en cursos, datos de contacto del propietario, foto del negocio y su ubicación en mapa, con posibilidad de editar la información.

### 5. Centro de Canje de Recompensas (`(main)/redeem.tsx`)
*   **Indicador de Puntos/Llaves:** Muestra de forma atractiva el balance total de llaves disponibles del colaborador.
*   **Catálogo de Premios (`GridRedeem`):** Cuadrícula interactiva con los productos, tarjetas de regalo o incentivos que se pueden adquirir usando las llaves acumuladas.
*   **Historial de Canjes (`ListRedeem`):** Registro detallado de las recompensas previamente solicitadas por el colaborador.

### 6. Configuración y Soporte (`(main)/settings.tsx`)
*   Personalización del perfil (ajustes de notificaciones push, alertas de sonido y vibración).
*   Sección de soporte técnico con **Chat en Vivo (`helpChat.tsx`)** integrado, simulando la interacción con un chatbot o agente de soporte de Coppel, y el acceso a los Términos y Condiciones del programa.

---

## 🏗️ Arquitectura y Estructura de Navegación

El proyecto está construido sobre **Expo Router**, utilizando un sistema de enrutamiento basado en archivos (File-based routing):

```text
CoppelNexus/
├── app/                        # Enrutamiento y pantallas principales
│   ├── _layout.tsx             # Proveedores globales de navegación
│   ├── index.tsx               # Redirección inicial al Splash
│   ├── (auth)/                 # Flujo de autenticación
│   │   ├── _layout.tsx         # Layout de autenticación
│   │   ├── splash.tsx          # Pantalla de carga
│   │   └── login.tsx           # Inicio de sesión
│   └── (main)/                 # Flujo principal de la aplicación
│       ├── _layout.tsx         # Configuración del menú y barras de navegación
│       ├── home.tsx            # Tablero principal con mapas y alertas
│       ├── microentrepreneurRegistry.tsx # Formulario multicapa de registro
│       ├── progress.tsx        # Lista de seguimiento de progreso educativo
│       ├── detail.tsx          # Detalle y KPIs de microempresario individual
│       ├── redeem.tsx          # Tienda de canje de llaves/recompensas
│       ├── settings.tsx        # Configuración general de la app
│       ├── (referral)/         # Vistas adicionales del registro
│       ├── (responsesRegister)/# Mensaje de éxito tras registrar una microempresa
│       └── (settings)/         # Ajustes específicos (sonidos, notificaciones, ayuda, chat)
├── src/
│   ├── components/             # Componentes visuales reutilizables (Botones, Modales, Mapas, etc.)
│   ├── hooks/                  # Lógica de negocio y hooks de React personalizados
│   └── themes/                 # Configuración visual (Paleta de colores, tipografías)
├── assets/                     # Recursos estáticos (Logotipos corporativos, mapas, imágenes)
└── package.json                # Configuración de dependencias
```

---

## webp 💻 Pila Tecnológica

La aplicación utiliza tecnologías modernas del ecosistema móvil:
*   **Framework Base:** [Expo (v52)](https://expo.dev/) y [React Native](https://reactnative.dev/) (con TypeScript) para la creación de la aplicación híbrida nativa.
*   **Estilos y UI:** [Tailwind CSS / NativeWind](https://www.nativewind.dev/) para el diseño responsivo, fluido y moderno.
*   **Enrutamiento:** [Expo Router](https://docs.expo.dev/router/introduction/) para navegación dinámica nativa.
*   **Formularios y Validación:** [React Hook Form](https://react-hook-form.com/) para el procesamiento optimizado de inputs.
*   **Iconografía:** [Lucide React Native](https://lucide.dev/) para iconos vectoriales minimalistas de alta resolución.
*   **Mapas y Ubicación:** [React Native Maps](https://github.com/react-native-maps/react-native-maps) para el geoposicionamiento y marcado de comercios.
*   **Multimedia:** [Expo AV](https://docs.expo.dev/versions/latest/sdk/av/) para el soporte de grabación y reproducción de audios diagnósticos.

---

## 🎨 Sistema de Diseños y Colores

La identidad visual está fuertemente alineada con los colores oficiales de **Coppel**, transmitiendo profesionalismo, confianza y dinamismo:

| Color | Código Hexadecimal | Propósito en la App |
| :--- | :--- | :--- |
| **Azul Coppel (Primary)** | `#006FB9` | Encabezados, botones primarios, enlaces y elementos activos primordiales. |
| **Amarillo Coppel (Accent)** | `#FFDC35` | Pantalla de Splash, indicadores especiales, acentos y llamadas a la acción. |
| **Éxito (Success)** | `#2E8241` | Estados aprobados, confirmaciones y recompensas sumadas. |
| **Error (Error)** | `#BA4B44` | Alertas críticas, campos incorrectos en formularios e indicaciones negativas. |
| **Gris Oscuro (TextPrimary)**| `#1B1A16` | Títulos principales, textos legibles y tipografías clave. |
| **Fondo General** | `#F1F4FA` | Color de fondo de los módulos que brinda frescura visual y legibilidad óptima. |

---

## 🔄 Flujo de Trabajo (Diagrama)

El siguiente flujo resume la experiencia del colaborador y del microempresario en Coppel Nexus:

```mermaid
graph TD
    A[Inicio de Sesión Colaborador] --> B[Tablero Principal / Home]
    B --> C[Referir Nuevo Microempresario]
    C --> C1[Paso 1: Datos del Propietario]
    C1 --> C2[Paso 2: Datos del Negocio + Foto]
    C2 --> C3[Paso 3: Ubicación + Mapa]
    C3 --> C4[Paso 4: Diagnóstico: Audio o Cuestionario]
    C4 --> D[Envío y Registro Exitoso]
    D --> E[Evaluación y Aprobación de Crédito]
    E -->|Aprobado/Pendiente| F[Seguimiento de Progreso Educativo]
    F -->|Completa Cursos / Webinars| G[Otorgamiento de Llaves al Colaborador]
    G --> H[Catálogo de Recompensas: Canjear Llaves]
```
