# DOCUMENTACIÓN DE FLUJOS DE CONVERSACIÓN - PROYECTO CHATBOT ONNUTRIVE

## Complemento de DOCUMENTACION_TECNICA.md

---

## 8. FLUJOS DE CONVERSACIÓN DETALLADOS

### 8.1 Máquina de Estados

El sistema CHATBOT ONNUTRIVE implementa una máquina de estados finita (FSM - Finite State Machine) para gestionar conversaciones multi-paso. Cada usuario tiene su propio estado independiente basado en su número de teléfono.

#### Objetos de Estado en Memoria

```javascript
// src/services/messageHandler.js líneas 19-22

class MessageHandler {
  constructor() {
    this.presupuestoState = {};      // Reservado (no implementado)
    this.perfilState = {};           // Planes nutricionales personalizados
    this.semanalFlow = {};           // Pedidos de viandas semanales
    this.usuario = {};               // Presupuestos empresariales
  }
}
```

**Estructura de cada objeto**:
```javascript
{
  "542645820093": {
    step: "ESTADO_ACTUAL",
    // ... datos adicionales según el flujo
  }
}
```

---

### 8.2 FLUJO 1: Bienvenida Inicial

#### Diagrama de Flujo

```
┌─────────────────────────────────────────┐
│ Usuario envía mensaje inicial          │
│ Ejemplos: "hola", "buenos días", etc.  │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│ handleTextMessage()                     │
│ Detecta saludo con isGreeting()        │
└───────────────┬─────────────────────────┘
                │
                ▼ Si es saludo
┌─────────────────────────────────────────┐
│ sendWelcomeText()                       │
│ Mensaje: "¡Hola [Nombre]! Bienvenido   │
│          a On Nutrive..."              │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│ listaWelcomeMenu()                      │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ MENÚ PRINCIPAL                      │ │
│ ├─────────────────────────────────────┤ │
│ │ • Viandas y Planes                  │ │
│ │ • Pastelería                        │ │
│ │ • Eventos                           │ │
│ │ • Otra consulta                     │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

#### Código Relevante

**Detección de Saludo** (líneas 957-960):
```javascript
isGreeting(message) {
  const greetings = ['hola', 'buenas', 'buenos días', 'buenas tardes',
                     'buenas noches', 'holi', 'que tal', 'como estas', 'hey'];
  return greetings.some(greeting => message.startsWith(greeting));
}
```

**Mensaje de Bienvenida** (líneas 322-328):
```javascript
async sendWelcomeText(to, senderInfo, messageId) {
  const name = this.getSenderName(senderInfo);
  const firstName = name.split(" ")[0];
  const welcomeMessage = `¡Hola${firstName ? ' ' + firstName : ''}! Bienvenido a *On* *Nutrive*. ¿En qué podemos ayudarte?\n_Este es un número exclusivo para Whatsapp_.`;
  await whatsappService.sendMessage(to, welcomeMessage, messageId);
  await this.listaWelcomeMenu(to, "Hola! Te doy la bienvenida 👋");
}
```

**Menú Principal** (líneas 780-799):
```javascript
async listaWelcomeMenu(to, msg = "¿En qué más puedo ayudarte?") {
  const listConfig = {
    headerText: msg,
    bodyText: "Elegí una opción y comenzamos:",
    footerText: "On Nutrive",
    buttonText: "Ver opciones",
    sections: [{
      title: "Elegí una opción",
      rows: [
        { id: "WELCOME_PARTICULARES", title: "Viandas y Planes" },
        { id: "WELCOME_PASTELERIA", title: "Pastelería" },
        { id: "WELCOME_EVENTOS", title: "Eventos" },
        { id: "WELCOME_ASESOR", title: "Otra consulta" },
      ],
    }],
  };
  await whatsappService.sendListMessage(to, listConfig);
}
```

---

### 8.3 FLUJO 2A: Viandas del Día

#### Diagrama de Flujo

```
Usuario selecciona "Viandas y Planes" (WELCOME_PARTICULARES)
                │
                ▼
┌─────────────────────────────────────────┐
│ handleListMessage()                     │
│ case WELCOME_PARTICULARES               │
└───────────────┬─────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────┐
│ sendMenuParticulares()                  │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ • Viandas del día                   │ │
│ │ • Viandas a elección                │ │
│ │ • Planes Nutricionales              │ │
│ └─────────────────────────────────────┘ │
└───────────────┬─────────────────────────┘
                │
                ▼ Usuario selecciona "Viandas del día"
┌─────────────────────────────────────────┐
│ handleInteractiveMessage()              │
│ case VIANDA_DEL_DIA                     │
└───────────────┬─────────────────────────┘
                │
                ├─→ Envía mensaje: "Te envío el menú..."
                │
                ├─→ Envía imagen: disponible.jpeg
                │
                ├─→ pedidosDia(to)
                │   └─→ Envía link de WhatsApp pre-rellenado
                │
                └─→ Vuelve al menú sendMenuParticulares()
```

#### Código Relevante

**Menú de Particulares** (líneas 169-178):
```javascript
async sendMenuParticulares(to) {
  const message = ("Elegí una opción y seguimos:")
  const buttons = [
    { type: 'reply', reply: { id: 'VIANDA_DEL_DIA', title: 'Viandas del día' } },
    { type: 'reply', reply: { id: 'VIANDA_ELEC', title: 'Viandas a elección' } },
    { type: 'reply', reply: { id: 'PLAN_NUTRI', title: 'Planes Nutricionales' } },
  ];
  await whatsappService.sendInteractiveButtons(to, message, buttons);
}
```

**Handler de Viandas del Día** (líneas 95-102):
```javascript
case 'VIANDA_DEL_DIA':
  await whatsappService.sendMessage(to, "Te envío el menú disponible de hoy:");
  await whatsappService.sendMediaMessage(to, 'image',
    'https://nywgcevjqwmtxralvijv.supabase.co/storage/v1/object/public/OnNutrive/disponible.jpeg',
    'Menú del Día');
  await this.pedidosDia(to);
  setTimeout(async () => {
    await this.sendMenuParticulares(to, "¿En qué más puedo ayudarte?");
  }, 2000);
  break;
```

**Generación de Link** (líneas 863-866):
```javascript
async pedidosDia(to) {
  await whatsappService.sendMessage(to, "Hacé tu pedido directamente con Exequiel desde este link.:");
  await whatsappService.sendMediaMessage(to, "link",
    "https://api.whatsapp.com/send/?phone=542645820093&text=Hola!+Quiero+pedir+viandas+del+día&type=phone_number&app_absent=0",
    "Viandas del día");
}
```

---

### 8.4 FLUJO 2B: Viandas a Elección (Menú Semanal)

#### Diagrama de Estados

```
INICIO: semanalFlow[phone] = undefined
    │
    ▼ Usuario selecciona "Viandas a elección"
┌─────────────────────────────────────────┐
│ viandasEleccion(to)                     │
│ • Envía información del servicio        │
│ • Envía imagen semanal.png              │
│ • Muestra botones:                      │
│   - Realizar un pedido                  │
│   - Ver menú semanal                    │
└───────────────┬─────────────────────────┘
                │
                ▼ Usuario presiona "Realizar un pedido"
┌─────────────────────────────────────────┐
│ handleInteractiveMessage()              │
│ case SEMANAL_CHAIN                      │
│ ↓                                       │
│ askNombreParaPedido(to)                 │
│                                         │
│ Estado: semanalFlow[phone] = {          │
│   step: "SEMANAL_NAME"                  │
│ }                                       │
│                                         │
│ Pregunta: "Indicame tu Nombre..."       │
└───────────────┬─────────────────────────┘
                │
                ▼ Usuario envía: "Juan Pérez"
┌─────────────────────────────────────────┐
│ handleTextMessage() detecta estado      │
│ ↓                                       │
│ pedidosSemanales(to, "Juan Pérez")      │
│                                         │
│ Estado: semanalFlow[phone] = {          │
│   step: "SEMANAL_METODO",               │
│   nombre: "Juan Pérez"                  │
│ }                                       │
│                                         │
│ ↓                                       │
│ askMetodoEntrega(to)                    │
│                                         │
│ Lista:                                  │
│ • 🏬 Retiro por local                   │
│ • 🚚 Envío a domicilio                  │
└───────────────┬─────────────────────────┘
                │
                ▼ Usuario selecciona "Retiro por local"
┌─────────────────────────────────────────┐
│ handleListMessage()                     │
│ case SEMANAL_RETIRA_LOCAL               │
│                                         │
│ Estado: semanalFlow[phone] = {          │
│   step: "SEMANAL_FINALIZADO",           │
│   nombre: "Juan Pérez",                 │
│   metodo: "SEMANAL_RETIRA_LOCAL"        │
│ }                                       │
│                                         │
│ ↓                                       │
│ evaluateSemanal(to)                     │
│   ↓                                     │
│   txtsemanal(to)                        │
│     • Genera link de WhatsApp con datos │
│     • Limpia estado: delete semanalFlow[phone]
└─────────────────────────────────────────┘
```

#### Código Relevante

**Información del Servicio** (líneas 364-383):
```javascript
async viandasEleccion(to, messageId) {
  const messagesemanal = `
    Cada lunes (con una semana de anticipación) te enviamos el menú con 6 opciones por día...
    🗓️Recordá que los pedidos semanales se reciben con una semana de anticipación
    👩🏻‍🍳Cocinamos solo lo que vas a comer: sin sobras, sin recalentados y cero desperdicios...
  `;
  await whatsappService.sendMessage(to, messagesemanal, messageId);
  await whatsappService.sendMediaMessage(to, 'image',
    'https://nywgcevjqwmtxralvijv.supabase.co/storage/v1/object/public/OnNutrive/semanal.png',
    'Menú Semanal');
  setTimeout(async () => {
    await this.haceTuPedido(to, "Realiza tu pedido ahora");
  }, 1000);
}
```

**Captura de Nombre** (líneas 356-362):
```javascript
async askNombreParaPedido(to) {
  if (!this.semanalFlow) this.semanalFlow = {};
  const state = this.semanalFlow[to] || {};
  state.step = 'SEMANAL_NAME';
  this.semanalFlow[to] = state;
  await whatsappService.sendMessage(to, "Por favor, indicame tu *Nombre* y *Apellido* 📝");
}
```

**Procesamiento del Nombre** (líneas 338-354):
```javascript
async pedidosSemanales(to, message) {
  const state = this.semanalFlow[to] || { step: "SEMANAL_NAME" };
  switch (state.step) {
    case "SEMANAL_NAME":
      state.nombre = message;
      state.step = "SEMANAL_METODO";
      this.semanalFlow[to] = state;
      await this.askMetodoEntrega(to);
      return;
    case "SEMANAL_METODO":
      return;
    default:
      await this.askNombreParaPedido(to);
      break;
  }
}
```

**Selección de Método de Entrega** (líneas 740-757):
```javascript
async askMetodoEntrega(to) {
  const listConfig = {
    headerText: "Método de entrega",
    bodyText: "¿Cómo querés recibir tu pedido? 👇",
    footerText: "On Nutrive",
    buttonText: "Ver opciones",
    sections: [{
      title: "Elegí una opción",
      rows: [
        { id: "SEMANAL_RETIRA_LOCAL", title: "🏬 Retiro por local" },
        { id: "SEMANAL_ENVIO_DOMICILIO", title: "🚚 Envío a domicilio" },
      ],
    }],
  };
  await whatsappService.sendListMessage(to, listConfig);
}
```

**Generación del Resumen** (líneas 868-878):
```javascript
async txtsemanal(to) {
  const data = this.semanalFlow[to];
  const whatsappLink =
    `Hola! Soy ${data.nombre}\n` +
    `🧾 El resumen de mi pedido para Viandas a elección:\n` +
    `🚚 Tipo de envío: ${(this.getnameEnvio(data.metodo))}\n`;
  const texto_codificado = encodeURIComponent(whatsappLink);
  await whatsappService.sendMessage(to,
    `https://api.whatsapp.com/send/?phone=542645820093&text=${texto_codificado}`);
  await this.repetidor(to);
}
```

---

### 8.5 FLUJO 3: Planes Nutricionales - Recomendación Personalizada

#### Diagrama de Estados

```
INICIO: perfilState[phone] = undefined
    │
    ▼ Usuario selecciona "Planes Nutricionales" → "Recomiendame"
┌──────────────────────────────────────────────────┐
│ handleInteractiveMessage()                       │
│ case RECOM                                       │
│ ↓                                                │
│ askObjetivo(to)                                  │
│                                                  │
│ Estado: perfilState[phone] = {                   │
│   step: "OBJETIVO"                               │
│ }                                                │
│                                                  │
│ Lista de objetivos:                              │
│ • 🔥 Bajar de peso (OBJ_BAJAR)                   │
│ • 🚫🌾 Sin harinas (PLAN_SIN_HARINAS)            │
│ • 🍗 Alto en Proteínas (OBJ_PROTEINA)            │
│ • 🩺🩸 Soy Diabético (PLAN_DIABETES)             │
│ • 🥗 Comer sano y Variado (PLAN_COMER_SANO)      │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼ Usuario selecciona "Bajar de peso"
┌──────────────────────────────────────────────────┐
│ handleListMessage()                              │
│ case OBJ_BAJAR                                   │
│ ↓                                                │
│ handlePerfilFlow()                               │
│                                                  │
│ Estado: perfilState[phone] = {                   │
│   step: "FRECUENCIA",                            │
│   objetivo: "OBJ_BAJAR"                          │
│ }                                                │
│                                                  │
│ ↓                                                │
│ askFrecuenciaEjercicio(to)                       │
│                                                  │
│ Lista de frecuencias:                            │
│ • Baja (FREC_BAJO)                               │
│ • Moderada (FREC_MOD)                            │
│ • Alta (FREC_ALTO)                               │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼ Usuario selecciona "Alta"
┌──────────────────────────────────────────────────┐
│ handleListMessage()                              │
│ case FREC_ALTO                                   │
│ ↓                                                │
│ handlePerfilFlow()                               │
│                                                  │
│ Estado: perfilState[phone] = {                   │
│   step: "FRECUENCIA",                            │
│   objetivo: "OBJ_BAJAR",                         │
│   frecuencia: "FREC_ALTO"                        │
│ }                                                │
│                                                  │
│ ↓                                                │
│ evaluatePerfil(to, senderInfo)                   │
│   ↓                                              │
│   Lógica de recomendación:                       │
│   if (objetivo === OBJ_BAJAR && frec === ALTO)   │
│     → Plan Fitness / Plan Fitness Plus           │
│                                                  │
│   ↓                                              │
│   Envía recomendación + imagen del plan          │
│   ↓                                              │
│   pedidosPlan(to, nombre, plan)                  │
│     • Genera link con resumen                    │
│                                                  │
│ delete perfilState[phone]                        │
└──────────────────────────────────────────────────┘
```

#### Matriz de Recomendación

| Objetivo | Frecuencia | Plan Recomendado |
|----------|-----------|------------------|
| Bajar de peso | Alta | Fitness / Fitness Plus |
| Bajar de peso | Moderada | Fitness / Hiperproteico |
| Bajar de peso | Baja | Hiperproteico / Balanceado |
| Alto en Proteínas | Alta | Fitness / Fitness Plus |
| Alto en Proteínas | Moderada | Fitness / Hiperproteico |
| Alto en Proteínas | Baja | Hiperproteico |
| Sin Harinas | Cualquiera | Hiperproteico |
| Diabético | Cualquiera | Diabético |
| Comer Sano | Cualquiera | Balanceado |

#### Código Relevante

**Lógica de Evaluación** (líneas 467-526):
```javascript
async evaluatePerfil(to, senderInfo) {
  const name = this.getSenderName(senderInfo);
  const firstName = name?.split(" ")[0] || "";
  const { objetivo, frecuencia } = this.perfilState[to];
  let mensaje = "";
  let planLink = "";
  let planNombre = "";

  if (objetivo === "OBJ_BAJAR") {
    if (frecuencia === "FREC_ALTO") {
      mensaje = `🥗 Te recomendamos el *Plan Fitness* o el *Plan Fitness Plus*.`;
      planLink = `https://...test_test.jpg`;
      planNombre = "Plan Fitness / Plan Fitness Plus";
    } else if (frecuencia === "FREC_MOD") {
      mensaje = `🍽️Te recomendamos el *Plan Fitness* o el *Plan Hiperproteico*.`;
      planLink = `https://...test_test.jpg`;
      planNombre = "Plan Fitness / Plan Hiperproteico";
    } else if (frecuencia == "FREC_BAJO") {
      mensaje = "Te recomendamos el *Plan Hiperproteico* o el *Plan Balanceado*";
      planLink = "https://...test_test.jpg";
      planNombre = "Plan Hiperproteico / Plan Balanceado";
    }
  } else if (objetivo === "OBJ_PROTEINA") {
    // Lógica similar para alto en proteínas...
  } else {
    mensaje = `🍽️ En base a tus respuestas, podemos orientarte con el plan más adecuado.`;
  }

  await whatsappService.sendMessage(to,
    `Perfecto ${firstName}!\n\n${mensaje}` +
    `🎯 Objetivo: ${this.getObjetivoNombre(objetivo)}\n` +
    `🔥 Actividad: ${this.getFrecuenciaNombre(frecuencia)}\n`
  );
  await whatsappService.sendMediaMessage(to, 'image', planLink, planNombre);
  await this.pedidosPlan(to, firstName, planNombre);
}
```

---

### 8.6 FLUJO 4: Presupuesto Empresarial

#### Diagrama de Estados Secuencial

```
INICIO: usuario[phone] = undefined
    │
    ▼ Usuario selecciona "Eventos" → Servicio (ej: Catering)
┌──────────────────────────────────────────────────┐
│ handleListMessage()                              │
│ case EMP_CATERING                                │
│                                                  │
│ Envía descripción del servicio                   │
│ ↓                                                │
│ menuPresupuesto_EMP(to)                          │
│                                                  │
│ Botones:                                         │
│ • Solicitar ahora (PRESUPUESTO_EMP)              │
│ • Otra consulta                                  │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼ Usuario presiona "Solicitar ahora"
┌──────────────────────────────────────────────────┐
│ handleInteractiveMessage()                       │
│ case PRESUPUESTO_EMP                             │
│ ↓                                                │
│ askNombreUsuario(to)                             │
│                                                  │
│ Estado: usuario[phone] = {                       │
│   step: "US_NAME"                                │
│ }                                                │
│                                                  │
│ Pregunta 1/5: "¿Nombre y Apellido?"              │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼ Usuario envía: "María González"
┌──────────────────────────────────────────────────┐
│ handleTextMessage() detecta usuario[phone]       │
│ ↓                                                │
│ presupuesto_EMP(to, "María González")            │
│                                                  │
│ Estado: usuario[phone] = {                       │
│   step: "EMP_NAME",                              │
│   US_NAME: "María González"                      │
│ }                                                │
│                                                  │
│ Pregunta 2/5: "¿Nombre de la empresa?"           │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼ Usuario envía: "Tech Solutions SA"
┌──────────────────────────────────────────────────┐
│ presupuesto_EMP(to, "Tech Solutions SA")         │
│                                                  │
│ Estado: usuario[phone] = {                       │
│   step: "EMP_EMAIL",                             │
│   US_NAME: "María González",                     │
│   EMP_NAME: "Tech Solutions SA"                  │
│ }                                                │
│                                                  │
│ Pregunta 3/5: "Email para contacto?"             │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼ Usuario envía: "maria@techsolutions.com"
┌──────────────────────────────────────────────────┐
│ presupuesto_EMP(to, "maria@techsolutions.com")   │
│                                                  │
│ Estado: usuario[phone] = {                       │
│   step: "EMP_PAX",                               │
│   US_NAME: "María González",                     │
│   EMP_NAME: "Tech Solutions SA",                 │
│   EMP_EMAIL: "maria@techsolutions.com"           │
│ }                                                │
│                                                  │
│ Pregunta 4/5: "¿Cuántas personas?"               │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼ Usuario envía: "50"
┌──────────────────────────────────────────────────┐
│ presupuesto_EMP(to, "50")                        │
│                                                  │
│ Estado: usuario[phone] = {                       │
│   step: "EMP_MESSAGE",                           │
│   US_NAME: "María González",                     │
│   EMP_NAME: "Tech Solutions SA",                 │
│   EMP_EMAIL: "maria@techsolutions.com",          │
│   EMP_PAX: "50"                                  │
│ }                                                │
│                                                  │
│ Pregunta 5/5: "¿Mensaje adicional?"              │
└────────────────────┬─────────────────────────────┘
                     │
                     ▼ Usuario envía: "Evento corporativo anual"
┌──────────────────────────────────────────────────┐
│ presupuesto_EMP(to, "Evento corporativo anual")  │
│                                                  │
│ Estado COMPLETO: usuario[phone] = {              │
│   step: "EMP_MESSAGE",                           │
│   US_NAME: "María González",                     │
│   EMP_NAME: "Tech Solutions SA",                 │
│   EMP_EMAIL: "maria@techsolutions.com",          │
│   EMP_PAX: "50",                                 │
│   EMP_MESSAGE: "Evento corporativo anual",       │
│   EMP_SERVICE: "EMP_CATERING"                    │
│ }                                                │
│                                                  │
│ ↓                                                │
│ resumen_EMP(to)                                  │
│   • Genera link de WhatsApp con todos los datos  │
│   • Formato:                                     │
│     Hola! Mi resumen para presupuesto:           │
│     📞 Contacto: María González                  │
│     🏢 Empresa: Tech Solutions SA                │
│     💼 Servicio: 🍽️ Catering para eventos        │
│     📧 Email: maria@techsolutions.com            │
│     👥 Participantes: 50                         │
│     📝 Mensaje: Evento corporativo anual         │
│                                                  │
│ delete usuario[phone]                            │
└──────────────────────────────────────────────────┘
```

#### Código Relevante

**Switch de Estados** (líneas 233-275):
```javascript
async presupuesto_EMP(to, message) {
  const state = this.usuario[to] || { step: "US_NAME" };
  let response;

  switch (state.step) {
    case 'US_NAME':
      state.US_NAME = message;
      state.step = 'EMP_NAME';
      this.usuario[to] = state;
      response = `Pregunta 2/5\n¿Cómo se llama la empresa?`;
      break;

    case 'EMP_NAME':
      state.EMP_NAME = message;
      state.step = 'EMP_EMAIL';
      this.usuario[to] = state;
      response = `Pregunta 3/5\nIndicanos un email para contacto`;
      break;

    case 'EMP_EMAIL':
      state.EMP_EMAIL = message;
      state.step = 'EMP_PAX';
      this.usuario[to] = state;
      response = `Pregunta 4/5\n¿Cuantas personas participarán?`;
      break;

    case 'EMP_PAX':
      state.EMP_PAX = message;
      state.step = 'EMP_MESSAGE';
      this.usuario[to] = state;
      response = `Pregunta 5/5\n¿Tienes algun mensaje adicional?`;
      break;

    case 'EMP_MESSAGE':
      state.EMP_MESSAGE = message;
      this.usuario[to] = state;
      await this.resumen_EMP(to);
      delete this.usuario[to];
      return;

    default:
      await this.askNombreUsuario(to);
      break;
  }

  if (response) {
    await whatsappService.sendMessage(to, response);
  }
}
```

**Generación del Resumen** (líneas 880-894):
```javascript
async resumen_EMP(to) {
  const data = this.usuario[to];
  await whatsappService.sendMessage(to, "Hacé tu pedido directamente con Exequiel desde este link.:");

  const textoplano =
    `Hola! Mi resumen para la solicitud de presupuesto:\n` +
    `📞 Contacto: ${data.US_NAME}\n` +
    `🏢 Nombre de la Empresa: ${data.EMP_NAME}\n` +
    `💼 Tipo de servicio: ${this.getnameEMP(data.EMP_SERVICE)}\n` +
    `📧 Email contacto: ${data.EMP_EMAIL}\n` +
    `👥 Cantidad de Participantes: ${data.EMP_PAX}\n` +
    `📝 Mensaje Final: ${data.EMP_MESSAGE}\n`;

  const texto_codificado = encodeURIComponent(textoplano);
  await whatsappService.sendMessage(to,
    `https://api.whatsapp.com/send/?phone=542645820093&text=${texto_codificado}`);
  await this.repetidor(to);
}
```

---

### 8.7 FLUJO 5: Derivación a Asesor

#### Diagrama Simplificado

```
Usuario selecciona "Otra consulta" (WELCOME_ASESOR)
    │
    ▼
┌──────────────────────────────────────────────────┐
│ handleListMessage()                              │
│ case WELCOME_ASESOR                              │
│ ↓                                                │
│ derivaAsesor(to)                                 │
│   • Mensaje: "Accedé a este link..."            │
│   • Link: https://api.whatsapp.com/send/...     │
│     Texto pre-rellenado:                         │
│     "Hola! Tengo una consulta particular: "      │
│   • Vuelve al menú principal                     │
└──────────────────────────────────────────────────┘
```

#### Código (líneas 837-845):
```javascript
async derivaAsesor(to) {
  await whatsappService.sendMessage(to,
    "Accedé a este link para comunicarte con un asesor 👇. Te responderá en cuanto esté disponible");

  const whatsappLink = `Hola! Tengo una consulta particular: `;
  const texto_codificado = encodeURIComponent(whatsappLink);

  await whatsappService.sendMessage(to,
    `https://api.whatsapp.com/send/?phone=542645820093&text=${texto_codificado}`);

  await this.repetidor(to);
}
```

---

### 8.8 Gestión de Ciclo de Vida del Estado

#### Inicialización de Estado

**Cuando se crea**:
```javascript
// Ejemplo: Flujo empresarial
if (!this.usuario) this.usuario = {};
const state = this.usuario[to] || {};
state.step = 'US_NAME';
this.usuario[to] = state;
```

#### Persistencia de Estado

**Estructura en memoria**:
```javascript
// Durante una conversación activa
this.usuario = {
  "542645820093": {
    step: "EMP_EMAIL",
    US_NAME: "María González",
    EMP_NAME: "Tech Solutions SA",
    EMP_SERVICE: "EMP_CATERING"
  },
  "542645555555": {
    step: "EMP_PAX",
    US_NAME: "Juan Pérez",
    EMP_NAME: "Acme Corp",
    EMP_SERVICE: "EMP_COFFEE_BREAK",
    EMP_EMAIL: "juan@acme.com"
  }
};
```

#### Limpieza de Estado

**Al finalizar un flujo**:
```javascript
// Después de enviar el resumen
await this.resumen_EMP(to);
delete this.usuario[to];  // ✅ Limpia el estado
```

**Problema Actual**: Si el servidor se reinicia, TODOS los estados se pierden.

---

### 8.9 Tabla de Transiciones de Estados

#### Flujo de Perfil Nutricional (perfilState)

| Estado Actual | Input | Próximo Estado | Acción |
|--------------|-------|---------------|--------|
| undefined | Usuario selecciona "Recomiendame" | OBJETIVO | Muestra lista de objetivos |
| OBJETIVO | Usuario selecciona objetivo | FRECUENCIA | Guarda objetivo, muestra lista de frecuencias |
| FRECUENCIA | Usuario selecciona frecuencia | (finalizado) | Evalúa perfil, recomienda plan, limpia estado |

#### Flujo de Pedido Semanal (semanalFlow)

| Estado Actual | Input | Próximo Estado | Acción |
|--------------|-------|---------------|--------|
| undefined | Usuario presiona "Pedir ahora" | SEMANAL_NAME | Pregunta nombre |
| SEMANAL_NAME | Usuario envía nombre | SEMANAL_METODO | Guarda nombre, muestra lista de métodos |
| SEMANAL_METODO | Usuario selecciona método | SEMANAL_FINALIZADO | Genera link, limpia estado |

#### Flujo Empresarial (usuario)

| Estado Actual | Input | Próximo Estado | Acción |
|--------------|-------|---------------|--------|
| undefined | Usuario presiona "Solicitar presupuesto" | US_NAME | Pregunta 1/5: Nombre |
| US_NAME | Usuario envía nombre | EMP_NAME | Pregunta 2/5: Empresa |
| EMP_NAME | Usuario envía empresa | EMP_EMAIL | Pregunta 3/5: Email |
| EMP_EMAIL | Usuario envía email | EMP_PAX | Pregunta 4/5: Participantes |
| EMP_PAX | Usuario envía cantidad | EMP_MESSAGE | Pregunta 5/5: Mensaje |
| EMP_MESSAGE | Usuario envía mensaje | (finalizado) | Genera resumen, limpia estado |

---

### 8.10 Detección de Intenciones

#### Funciones de Detección

**1. Detección de Saludo** (líneas 957-960):
```javascript
isGreeting(message) {
  const greetings = ['hola', 'buenas', 'buenos días', 'buenas tardes',
                     'buenas noches', 'holi', 'que tal', 'como estas', 'hey'];
  return greetings.some(greeting => message.startsWith(greeting));
}
```

**2. Detección de Menú Semanal** (líneas 962-969):
```javascript
isMenuSemanal(text) {
  return (
    text.includes("menú semanal") ||
    text.includes("menu semanal") ||
    text.includes("menu de la semana") ||
    text.includes("menú de esta semana")
  );
}
```

**3. Detección de Planes** (líneas 930-947):
```javascript
detectPlanRequest(message) {
  const planKeywords = {
    'fitness plus': 'CONOCER_FITNESS_PLUS',
    'fitness': 'CONOCER_FITNESS',
    'hiperproteico': 'CONOCER_HIPERPROTEICO',
    'diabético': 'CONOCER_DIABETICO',
    'diabetico': 'CONOCER_DIABETICO',
    'comer saludable': 'CONOCER_COMER_SALUDABLE',
    'saludable': 'CONOCER_COMER_SALUDABLE'
  };

  for (const key in planKeywords) {
    if (message.includes(key)) {
      return planKeywords[key];
    }
  }
  return null;
}
```

#### Prioridad de Procesamiento

**Orden de evaluación en handleTextMessage** (líneas 46-86):
```
1. isGreeting() → Bienvenida
2. isMenuSemanal() → Información del menú
3. detectPlanRequest() → Información de planes
4. usuario[to] existe → Flujo empresarial
5. semanalFlow[to] existe → Flujo de pedido
6. Ninguna coincidencia → Silencio (forzar uso del menú)
```

---

## RESUMEN DE FLUJOS

### Características Comunes

✅ **Todos los flujos**:
- Usan estado en memoria basado en número de teléfono
- Retornan al menú principal al finalizar
- Generan links de WhatsApp con datos pre-rellenados
- Limpian el estado al compleCHATBOT ONNUTRIVEe

❌ **Limitaciones**:
- Estado se pierde con restart del servidor
- No hay persistencia de historial
- No hay timeout de inactividad
- No hay límite de intentos fallidos

### Métricas de Flujos

| Flujo | Pasos Mínimos | Mensajes del Bot | Estados | Complejidad |
|-------|--------------|-----------------|---------|-------------|
| Bienvenida | 1 | 2 | 0 | Baja |
| Viandas del día | 2 | 3 | 0 | Baja |
| Menú semanal | 3 | 6 | 3 | Media |
| Plan personalizado | 3 | 5 | 2 | Media |
| Plan directo | 2 | 3 | 0 | Baja |
| Presupuesto empresarial | 6 | 8 | 6 | Alta |
| Derivar asesor | 2 | 2 | 0 | Baja |

**Total de estados únicos**: 11
**Total de transiciones**: 24
**Flujos con estado**: 3 (perfilState, semanalFlow, usuario)
