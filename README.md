# Proyecto Final: Aseguramiento de la Calidad del Software (QA)

**Pontificia Universidad Católica del Ecuador - Manabí**  
**Carrera:** Software  
**Materia:** Diseño y Calidad del Software  
**Docente:** Victor Hugo Alonzo Palacios  
**Periodo:** PAO 2025-01  

**Estudiantes:**

- Mateo Coveña
- Samuel Vega

---

## Descripción del Proyecto

Este repositorio contiene la suite de pruebas automatizadas y los artefactos de QA diseñados para validar la aplicación web **"FinanzasPro"**.

El objetivo principal es demostrar la implementación de estrategias de testing en diferentes capas de la aplicación (Backend, Frontend y UI) para garantizar la funcionalidad, fiabilidad y experiencia de usuario.

### Herramientas Utilizadas

1. **Cypress:** Para pruebas E2E (End-to-End) que simulan el flujo completo del usuario en el navegador.
2. **Postman:** Para pruebas de integración de API, validando endpoints, códigos de estado y lógica de negocio.
3. **Katalon Recorder:** Para automatización ligera de navegación y pruebas de regresión visual.

> **Nota Importante:**  
> Este repositorio **NO contiene el código fuente de la aplicación FinanzasPro**, ya que se trata de un desarrollo privado. Este repositorio aloja únicamente los scripts de prueba. Para que las pruebas se ejecuten exitosamente, la aplicación objetivo debe estar corriendo localmente en el puerto `3000` (Frontend) y `3001` (Backend).

---

## Estructura del Repositorio

```text
VixFinanzas-PruebasCalidad/
│
├── cypress/                 # Directorio principal de Cypress
│   ├── e2e/                 # Scripts de prueba (.cy.ts)
│   ├── fixtures/            # Datos de prueba estáticos (JSON)
│   └── support/             # Comandos personalizados y configuración
│
├── postman/                 # Archivos de exportación de Postman
│   ├── FinanzasPro.postman_collection.json  # Colección de Tests
│   └── FinanzasPro.postman_environment.json # Variables de Entorno
│
├── katalon/                 # Scripts grabados con Katalon
│   └── FinanzasPro_Suite.html               # Suite de pruebas exportada
│
├── cypress.config.ts        # Archivo de configuración de Cypress
├── package.json             # Dependencias del proyecto (Node.js)
├── tsconfig.json            # Configuración de TypeScript
└── README.md                # Documentación de ejecución
```

---

## Guía de Instalación

Para ejecutar los scripts de Cypress, es necesario preparar el entorno de desarrollo.

### 1. Requisitos Previos

- Tener instalado **Node.js** (v16 o superior).
- Navegador **Google Chrome** o **Microsoft Edge**.

### 2. Instalación de Dependencias

Abra una terminal en la raíz de este proyecto y ejecute:

```bash
npm install
```

Esto instalará Cypress y las librerías de TypeScript necesarias.

---

## ▶Ejecución de Pruebas

A continuación se detalla cómo ejecutar cada suite de pruebas.

### 1. Pruebas E2E con Cypress

Estas pruebas cubren: Login, Registro, Creación de Transacciones, Presupuestos y Diseño Responsivo.

#### Opción A: Interfaz Gráfica (Recomendado)

1. Ejecute el comando:

```bash
npx cypress open
```

1. En la ventana emergente, seleccione **"E2E Testing"**.
2. Seleccione su navegador preferido (Chrome/Edge) y haga clic en **"Start E2E Testing"**.
3. Haga clic en cualquiera de los archivos listados (ej: `auth.cy.ts` o `transactions.cy.ts`) para ver la prueba correr en tiempo real.

#### Opción B: Modo Headless (Consola)

Para correr todas las pruebas sin abrir el navegador:

```bash
npx cypress run
```

### 2. Pruebas de API con Postman

Estas pruebas validan los 10 endpoints principales del Backend.

1. Abra la aplicación de escritorio **Postman**.
2. Haga clic en **File > Import**.
3. Arrastre los dos archivos ubicados en la carpeta `/postman` de este repositorio.
4. En la esquina superior derecha de Postman, seleccione el entorno **"FinanzasPro Env"** (o el nombre importado).
5. Seleccione la colección **"FinanzasPro API Tests"** en el panel izquierdo.
6. Haga clic en el botón **"Run" > "Run FinanzasPro API Tests"**.
7. Verifique que los tests pasen (Status 200/201 y tiempos < 500ms).

### 3. Pruebas de UI con Katalon Recorder

Estas pruebas validan la navegación básica y la carga de elementos.

1. Instale la extensión **Katalon Recorder** en su navegador (Chrome/Firefox).
2. Abra la extensión haciendo clic en el icono en la barra de herramientas.
3. Haga clic en el icono de carpeta **"Open Test Suite"**.
4. Navegue a la carpeta `/katalon` de este repositorio y seleccione el archivo `.html`.
5. Haga clic en el botón **"Play Suite"** para reproducir las acciones grabadas.

---

## Resultados Esperados

Si la aplicación FinanzasPro está en ejecución, debería obtener los siguientes resultados:

- **Cypress:** 11 Tests Aprobados (Passing).
- **Postman:** 10 Tests Aprobados, 0 Fallidos.
- **Katalon:** Ejecución completa de la suite "Navegación y Auth" sin errores de timeout.

Para evidencia visual de estos resultados, por favor consulte el Informe Técnico PDF entregado adjunto a este proyecto.
