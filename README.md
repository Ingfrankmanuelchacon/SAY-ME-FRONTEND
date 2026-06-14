# SAY-ME-FRONTEND

Frontend en **Next.js** para **Trámites Venezuela**.

---

## Estado actual (importante saber)

- El **README del directorio raíz** estaba vacío; ahora contiene un resumen actualizado del estado del proyecto.
- La aplicación Next.js dentro de `tramitesvenezuela/` todavía está en gran parte en el **template base de `create-next-app`**:
  - `src/app/page.tsx` todavía muestra la pantalla de inicio por defecto.
  - `src/app/layout.tsx` todavía usa el metadata/estilo de arranque del template.
- Aunque el proyecto incluye dependencias típicas para una app real (formularios, validación, requests, tablas, gráficos, PDF, etc.), **esas funcionalidades aún no están conectadas** en las pantallas por defecto.

---

## Stack tecnológico

- **Next.js (App Router)** — `next` (v16.2.9)
- **React** — v19.2.4
- **TypeScript** — v5
- **Estilos/UI** — Tailwind CSS v4 + tema shadcn (`shadcn/tailwind.css`)
- **UI primitives** — Radix UI (`radix-ui`)
- **Iconos** — `lucide-react`
- **Data fetching/cache** — `@tanstack/react-query`
- **Tablas** — `@tanstack/react-table`
- **Formularios + validación** — `react-hook-form` + `zod`
- **HTTP client** — `axios`
- **Gráficos** — `recharts`
- **Render de PDF** — `react-pdf`

---

## Estructura del proyecto

En la raíz del repo:

- `tramitesvenezuela/` — la aplicación Next.js.

Dentro de `tramitesvenezuela/`:

- `src/app/`
  - `page.tsx` — página principal (aún template)
  - `layout.tsx` — layout raíz + metadata (aún template)
  - `globals.css` — setup de Tailwind/shadcn
- `src/components/`
  - `ui/` — componentes estilo shadcn (ej.: `button.tsx`)
- `src/lib/`
  - `utils.ts` — utilidades compartidas

---

## Cómo ejecutar

Ejecuta comandos desde `tramitesvenezuela/`:

### Opción recomendada: pnpm

```bash
cd tramitesvenezuela
pnpm dev
```

### Alternativa: npm

```bash
cd tramitesvenezuela
npm install
npm run dev
```

URL:

- http://localhost:3000

---

## Implementado vs. pendiente

**Implementado (scaffold):**

- Estructura Next.js + TypeScript usando `src/app/*`.
- Integración base de Tailwind/shadcn en `globals.css`.
- Patrón de componentes UI bajo `src/components/ui/`.

**Pendiente / no reflejado aún en la UI por defecto:**

- Lógica de negocio de “trámites” (pantallas específicas) no aparece en el `app/page.tsx` actual.
- Falta probablemente conectar/armar:
  - llamadas a API con `axios`
  - formularios con `react-hook-form` + validación `zod`
  - consultas con TanStack Query
  - tablas/gráficos/PDF dentro de componentes reales

---

## Dónde contribuir / extender

- Crear nuevas pantallas bajo `tramitesvenezuela/src/app/` siguiendo App Router.
- Reutilizar/crear componentes en `tramitesvenezuela/src/components/`.
- Alias de rutas:
  - `@/*` apunta a `tramitesvenezuela/src/*` (configurado en `tsconfig.json`).

---

## Estructura feature-driven (actual)

El proyecto ya está organizado con una estructura **feature-driven** dentro de `tramitesvenezuela/src/features/`, con cada feature encapsulando su dominio.

- `src/features/home/` — landing / acceso inicial
- `src/features/login/` — autenticación
- `src/features/configuracion/` — configuración
- `src/features/documentos/` — documentos
- `src/features/ingesta/` — ingesta
- `src/features/verificacion/` — verificación

Las pantallas se definen en `src/app/**` (App Router) y consumen lógica/reutilización desde `src/features/**` y `src/lib/**`.

---

## Notas de configuración

- `next.config.ts` está en modo placeholder (sin configuración específica aún).
- ESLint está basado en defaults de Next.js.

---

Este README refleja el **estado actual del proyecto** y su estructura feature-driven. A medida que se conecten las pantallas con la lógica real (API, formularios, validaciones, etc.), esta sección debe mantenerse al día.
