# E2E web con Playwright: login con 2FA por email

[![E2E Tests](https://github.com/maller993/playwright-2fa-e2e/actions/workflows/e2e.yml/badge.svg)](https://github.com/maller993/playwright-2fa-e2e/actions)

**María Aller** · QA Automation Engineer (SR) · [LinkedIn](https://www.linkedin.com/in/maria-aller/) · [aller.maru@gmail.com](mailto:aller.maru@gmail.com)

## Sobre este proyecto

Suite de pruebas E2E con **Playwright + TypeScript** para un flujo de login con **doble factor de autenticación por email**: el test dispara el login, lee el código de 6 dígitos desde un buzón real (Mailpit) y completa el flujo, como lo haría un usuario.

> La app que se prueba es una **demo mínima creada solo para este portfolio**. No es código de ningún empleador: reproduce el tipo de flujo que automatizo en el trabajo (2FA con validación de códigos por email) sin exponer nada privado.

### Qué demuestra

- Automatización de un flujo **multi-sistema**: navegador + servidor SMTP + API del buzón.
- Tests **independientes y paralelizables**: cada test usa un usuario (email) único.
- **Sin esperas fijas** para sincronizar: el código del email se espera con `expect.poll`.
- **Page Object Model** con locators accesibles (`getByRole`, `getByLabel`), sin selectores CSS frágiles.
- **Casos negativos y de seguridad**, no solo el camino feliz.
- Ejecución en **CI** (GitHub Actions) con Mailpit como service container y reporte HTML como artifact.

## Stack

| Herramienta | Rol |
| --- | --- |
| Playwright | Framework de automatización E2E |
| TypeScript | Tipado estático y mejor DX |
| Node.js 20+ | Entorno de ejecución |
| Mailpit | Buzón SMTP local con API HTTP, donde se lee el código |
| Express + Nodemailer | App demo con login y 2FA por email |
| Docker | Levantar Mailpit en local y en CI |
| GitHub Actions | Integración continua |

## Arquitectura

![Arquitectura del E2E con 2FA](./assets/mermaid-diagram.png)

## Escenarios cubiertos

| # | Escenario | Resultado esperado |
| --- | --- | --- |
| 1 | Login con el código recibido por email | Accede al dashboard |
| 2 | Formato del email de verificación | Asunto correcto y código de 6 dígitos |
| 3 | Código incorrecto | Error con los intentos restantes |
| 4 | 3 códigos incorrectos | Intento bloqueado; el código real ya no sirve |
| 5 | Reenviar el código | El código anterior queda invalidado |
| 6 | Credenciales inválidas | Error y **no** se envía ningún email |
| 7 | Ruta protegida sin sesión | Redirige al login |
| 8 | Cerrar sesión | Vuelve al login y la ruta queda protegida |

### Reglas de la app demo

- Cualquier email `@demo.test` con la contraseña `Passw0rd!` es un usuario válido.
- El código es de 6 dígitos y vence a los 5 minutos.
- 3 códigos incorrectos bloquean el intento.
- Reenviar el código invalida el anterior.

## Estructura

```
playwright-2fa-e2e/
├── demo-app/                 # App demo: login + 2FA por email (Express + Nodemailer)
├── tests/
│   ├── pages/                # Page Objects (login, verificación, dashboard)
│   ├── helpers/mailpit.ts    # Cliente de la API de Mailpit (espera y lee el código)
│   ├── fixtures.ts           # Fixtures: usuario único, page objects, mailpit
│   └── 2fa-login.spec.ts     # Los 8 escenarios
├── global-setup.ts           # Falla con un mensaje claro si Mailpit no está levantado
├── docker-compose.yml        # Mailpit
├── playwright.config.ts
└── .github/workflows/e2e.yml # CI
```

## Cómo correrlo

### Requisitos

- **Node.js 20 o superior**
- **Git**
- **Mailpit**, para capturar los emails enviados durante los tests.
- **Docker** (opcional, si elegís la opción A).

### 1. Clonar el repositorio

Abrí una terminal y ejecutá:

```bash
git clone https://github.com/maller993/playwright-2fa-e2e.git
```

Entrá en la carpeta del proyecto:

```bash
cd playwright-2fa-e2e
```

**Importante:** todos los comandos siguientes deben ejecutarse desde esta carpeta.

### 2. Instalar dependencias y Chromium

```bash
npm install
npx playwright install chromium
```

Esto instala las dependencias del proyecto y el navegador que utilizará Playwright para ejecutar los tests.

### 3. Levantar el buzón de emails (Mailpit)

Mailpit captura los emails enviados por la aplicación durante las pruebas, sin necesidad de utilizar un servicio de correo real.

Podés utilizar cualquiera de estas dos opciones:

**Opción A: Docker (recomendada)**

Asegurate de tener Docker Desktop instalado y abierto. Desde la carpeta del proyecto ejecutá:

```bash
npm run mail:up
```

**Opción B: Instalación directa**

Si preferís no utilizar Docker, instalá Mailpit siguiendo las [instrucciones oficiales](https://mailpit.axllent.org/docs/install/).

En macOS con Homebrew:

```bash
brew install mailpit
```

Luego ejecutalo:

```bash
mailpit
```

**Importante:** Mailpit queda corriendo en esa terminal. No la cierres. Abrí una segunda terminal para continuar con los siguientes pasos.

La interfaz web de Mailpit estará disponible en:

http://localhost:8025

### 4. Ejecutar los tests

Desde otra terminal, ubicada en la carpeta del proyecto, ejecutá:

```bash
npm test
```

La aplicación demo se inicia automáticamente durante la ejecución de los tests.

Playwright ejecutará los escenarios E2E y enviará los emails al servidor SMTP local de Mailpit.

Podés observar los emails generados en tiempo real desde:

http://localhost:8025

### 5. Consultar el reporte HTML

Una vez finalizada la ejecución, generá y abrí el reporte con:

```bash
npm run report
```

### 6. Detener Mailpit

Cuando termines de ejecutar los tests:

- **Con Docker:** desde la carpeta del proyecto ejecutá:

```bash
npm run mail:down
```

- **Con instalación directa:** volvé a la terminal donde está corriendo Mailpit y presioná `Ctrl + C`.

---

**Resumen del flujo:**

1. Clonar el repositorio.
2. Instalar dependencias y Chromium.
3. Levantar Mailpit.
4. Ejecutar `npm test` desde otra terminal.
5. Consultar el reporte HTML con `npm run report`.
6. Detener Mailpit.
```

Mientras corrés los tests podés ver los emails reales en [http://localhost:8025](http://localhost:8025). Para apagar el buzón con Docker: `npm run mail:down`. Con la opción B, cortá el proceso con `Ctrl + C`.
```

Mientras corrés los tests podés ver los emails reales en [http://localhost:8025](http://localhost:8025). Para apagar el buzón (Docker): `npm run mail:down`.

## Decisiones de diseño

- **Un email único por test, en lugar de vaciar el buzón.** Vaciar el buzón antes de cada test rompe la ejecución en paralelo: un test borraría los mensajes de otro. Con direcciones únicas (`qa-xxxxxxxx@demo.test`) cada test lee solo lo suyo.
- **`expect.poll` en lugar de `sleep`.** El email llega de forma asíncrona. Se consulta el buzón con reintentos y un timeout acotado: el test avanza apenas llega el mensaje y falla con un mensaje claro si no llega.
- **Una única espera fija, aislada y documentada.** Probar que *no* llega un email obliga a esperar un tiempo acotado (`expectNoMail`). Está en el helper, explicada, y es la única de toda la suite.
- **Locators por rol y label.** Reflejan cómo un usuario (o un lector de pantalla) encuentra los elementos y sobreviven a cambios de estilos o de estructura del DOM.
- **Los tests no conocen el código del servidor.** Solo interactúan por UI y por el buzón, igual que en un sistema real.

## Próximos pasos

- Cobertura de expiración del código (requiere controlar el TTL del servidor en test).
- Pruebas de accesibilidad del flujo (`@axe-core/playwright`).
- Ejecución en múltiples navegadores.

## Otros proyectos

- [playwright-api-testing](https://github.com/maller993/playwright-api-testing): tests de API REST con Playwright y TypeScript, con CI en GitHub Actions.
- [maestro-auxio-e2e](https://github.com/maller993/maestro-auxio-e2e): E2E Android con Maestro sobre Auxio, un reproductor de música open source.
