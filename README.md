# UI Kit - React Components Library

Un kit de componentes UI completo y reutilizable construido con **React**, **TypeScript**, **Tailwind CSS** y **Storybook**. Diseñado para copiar y pegar en proyectos de frontend, permitiendo enfocar el desarrollo en la lógica de negocio y backend.

## 🚀 Características

- **📦 Componentes modulares** - Más de 50 componentes organizados por categorías
- **🎨 Tailwind CSS** - Estilos utilitarios y personalización completa
- **📱 Responsive** - Todos los componentes adaptativos por defecto
- **♿ Accesible** - Cumple estándares WCAG y mejores prácticas
- **📚 Storybook** - Documentación interactiva y playground
- **🔧 TypeScript** - Tipado completo para mejor DX
- **⚡ Optimizado** - Construido con Vite para máximo rendimiento

## 🛠️ Tecnologías

- **React 18** - Framework principal
- **TypeScript** - Tipado estático
- **Tailwind CSS** - Framework de estilos
- **Storybook** - Documentación de componentes
- **Vite** - Build tool y dev server
- **Lucide React** - Iconografía

## 📁 Estructura del Proyecto

```
ui-kit/
├── components/          # Componentes organizados por categoría
│   ├── layout/         # Containers, Headers, Cards, etc.
│   ├── navigation/     # Buttons, Links, Tabs, etc.
│   ├── forms/          # Inputs, Selects, DatePickers, etc.
│   ├── feedback/       # Modals, Alerts, Toasts, etc.
│   ├── display/        # Tables, Badges, Avatars, etc.
│   └── advanced/       # Components complejos opcionales
├── layouts/            # Layouts predefinidos
├── templates/          # Páginas y secciones completas
├── utils/              # Utilidades y hooks
├── styles/             # Estilos globales
└── docs/               # Documentación

```

## 🚀 Inicio Rápido

### Instalación

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/ui-kit.git
cd ui-kit

# Instalar dependencias
npm install

# Iniciar Storybook
npm run storybook

# Iniciar servidor de desarrollo
npm run dev

```

### Uso Básico

1. **Navega por los componentes** en Storybook para explorar todas las opciones disponibles
2. **Copia el código** del componente que necesites
3. **Pégalo en tu proyecto** y ajusta según sea necesario

```tsx
// Ejemplo: Usar un Button component
import { Button } from './components/navigation/Button'

function App() {
  return (
    <Button variant="primary" size="lg">
      Click me!
    </Button>
  )
}

```

## 📋 Categorías de Componentes

### 🏗️ Layout

- **Container** - Grid/Flex containers responsivos
- **Header** - Navbar con múltiples variantes
- **Sidebar** - Sidebar responsive y colapsable
- **Footer** - Footer básico y completo
- **Card** - Cards con diferentes estilos

### 🧭 Navigation

- **Button** - Primary, secondary, icon, destructive, loading
- **Link** - NavLink y enlaces externos
- **Breadcrumbs** - Con separadores customizables
- **Pagination** - Simple y completa
- **Tabs** - Horizontal y vertical

### 📝 Forms

- **Input** - Text, email, password, number
- **Textarea** - Con auto-resize
- **Checkbox** - Individual y grupos
- **RadioGroup** - Radio buttons agrupados
- **Switch** - Toggle switch
- **Select** - Dropdown simple
- **Combobox** - Con búsqueda y filtrado
- **DatePicker** - Calendar picker
- **FileUpload** - Drag & drop con preview
- **Slider** - Range slider
- **FormField** - Wrapper con label/error/help

### 💬 Feedback

- **Modal** - Dialog, confirmación, pantalla completa
- **Alert** - Success, warning, error, info
- **Toast** - Notificaciones temporales
- **Loader** - Spinner con variantes
- **ProgressBar** - Linear y circular
- **Skeleton** - Loading placeholders
- **Tooltip** - Hover/click tooltip
- **Popover** - Click popover

### 📊 Display

- **Table** - Con sorting, paginación, selección
- **Badge** - Status badges y chips
- **Avatar** - Usuario, placeholder, grupos
- **Divider** - Separadores horizontales/verticales
- **Accordion** - Contenido colapsable
- **Stepper** - Progress wizard

### 🔥 Advanced (Opcional)

- **Calendar** - Calendario completo
- **Chart** - Charts básicos con Recharts
- **ColorPicker** - Selector de colores
- **CommandPalette** - Búsqueda estilo Cmd+K
- **CodeEditor** - Con syntax highlighting

## 🎨 Layouts Predefinidos

- **AppLayout** - Layout principal con sidebar
- **AuthLayout** - Para login/registro
- **DashboardLayout** - Admin dashboard
- **LandingLayout** - Marketing pages
- **DocsLayout** - Documentación

## 📄 Templates Listos

### Páginas Completas

- Landing Page con hero + features + CTA
- Login/Signup forms
- Dashboard con métricas
- Perfil de usuario
- Configuraciones
- Lista con tabla
- Formularios complejos
- Página 404

### Secciones Reutilizables

- Hero sections (múltiples variantes)
- Features grid/list
- Testimonials
- Pricing plans
- FAQ accordions
- Contact forms
- Call-to-action sections

## 📚 Scripts Disponibles

```bash
npm run dev          # Servidor de desarrollo
npm run build        # Build para producción
npm run preview      # Preview del build
npm run storybook    # Iniciar Storybook
npm run build-storybook  # Build Storybook
npm run lint         # Linter
npm run type-check   # Verificación de tipos

```

## 🤝 Flujo de Trabajo Recomendado

1. **Explora** en Storybook los componentes disponibles
2. **Identifica** los componentes que necesitas para tu proyecto
3. **Copia** el código desde la pestaña "Docs" o "Code" en Storybook
4. **Pega** en tu proyecto y ajusta estilos/comportamiento
5. **Personaliza** colores y estilos según tu marca
6. **Enfócate** en la lógica de negocio y backend
