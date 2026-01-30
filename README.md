# Business Cards App

Una aplicación web moderna que muestra una galería de tarjetas de presentación digitales con efectos 3D y animaciones interactivas.

## Características

- **Galería Dinámica**: Grid responsivo que se adapta a cualquier tamaño de pantalla
- **Animaciones 3D**: Efecto flip al hacer hover con transiciones suaves
- **Filtros por Categoría**: Diseño, Desarrollo, Marketing, Negocios
- **Modal de Detalle**: Información completa del perfil al hacer clic
- **API Real**: Integración con Random User API para datos auténticos
- **Diseño Moderno**: Gradientes, sombras y microinteracciones profesionales

## Arquitectura

```
src/
  components/          # Componentes de UI
    layout/            # Header y Layout wrapper
    cards/             # Tarjetas y grid
    filters/           # Sistema de filtros
    modal/             # Modal de perfil
    common/            # Componentes reutilizables
  hooks/               # Custom React hooks
  services/            # Llamadas a API
  utils/               # Utilidades y constantes
  styles/              # Estilos globales

```

## Instalación Rápida

```bash
cd business-cards-app
npm install
npm run dev
```

La app estará disponible en `http://localhost:3000`

---

## ¿Qué archivos revisar primero?
1. **src/App.jsx** - Punto de entrada, se ve cómo se orquesta todo
2. **src/hooks/useProfiles.js** - Se ve cómo se separa la lógica
3. **src/components/cards/BusinessCard.jsx** - Componente principal


## Scripts Disponibles

```bash
npm run dev      # Servidor de desarrollo
npm run build    # Build de producción
npm run preview  # Preview del build
npm run lint     # Linting
```

## Tecnologías

- **React 18** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **Lucide React** - Iconos
- **Random User API** - Datos de perfiles

## Decisiones de Diseño

- **Gradientes oscuros**: Para un look moderno y profesional
- **Animaciones sutiles**: Mejoran UX sin distraer
- **Responsivo first**: Mobile, tablet y desktop
- **Accesibilidad**: Labels ARIA y contraste adecuado

## Licencia

MIT

---

**Desarrollado con <3 como proyecto de portafolio profesional**
