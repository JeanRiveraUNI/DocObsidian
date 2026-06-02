# Informe de Análisis del Proyecto: DevGravityWeb

## Resumen Ejecutivo
El proyecto **DevGravityWeb** es una aplicación web tipo "Landing Page" (página de aterrizaje) construida con las últimas tecnologías del ecosistema de Angular. Está diseñada para presentar los servicios de "DevGravity", una agencia o empresa de software de "nueva generación" enfocada en ofrecer soluciones tecnológicas ágiles y modernas, particularmente orientadas a PYMES en Latinoamérica (con mención específica a Chile, ej. contacto vía WhatsApp, Santiago).

## Arquitectura y Tecnologías
La aplicación utiliza un stack moderno y eficiente:
- **Framework Core**: [Angular](https://angular.dev/) versión 21.2.0.
- **Estilos**: [Tailwind CSS v4](https://tailwindcss.com/) (integrado mediante `@tailwindcss/postcss`).
- **Iconografía**: [Lucide Angular](https://lucide.dev/) (`lucide-angular`), para el renderizado de iconos de manera ligera.
- **Estructura del Proyecto**: Angular CLI estándar, utilizando el paradigma de **Standalone Components** (Componentes Independientes), evitando la complejidad del clásico `app.module.ts`.

## Estructura de Código y Diseño

### Componente Principal (`app.ts` / `app.html`)
Toda la lógica de presentación actual reside en un único componente raíz (`App`):
- **Manejo de Estado Moderno**: Utiliza **Signals** (`signal`, `effect`) introducidos en las versiones recientes de Angular para gestionar de forma reactiva:
  - `darkMode`: Habilita o deshabilita el modo oscuro.
  - `mobileMenuOpen`: Controla la apertura del menú lateral en dispositivos móviles.
- **Efectos Secundarios (`effect`)**: Se utiliza para inyectar/remover la clase `dark` directamente en la etiqueta `<html>` del documento, interactuando con el soporte de modo oscuro de Tailwind CSS.

### Interfaz de Usuario y UX (`app.html`)
El documento HTML (`app.html`) está estructurado en secciones semánticas muy claras:
1. **Navegación (Navbar)**: 
   - Transparente con efecto *backdrop-blur*.
   - Botón para alternar Modo Oscuro/Claro.
   - Menú móvil desplegable tipo *Drawer* con animaciones personalizadas (keyframes de CSS: `slideInRight`, `fadeIn`).
2. **Hero Section (Inicio)**: Título principal atractivo, call-to-action directo, y un gráfico abstracto hecho con `<svg>` animado con efecto flotante (`animate-float`).
3. **Historia**: Sección narrativa explicando los orígenes del equipo (instituciones como Duoc, Inacap).
4. **Pilares**: Bloque informativo de 3 columnas (Cercanía Real, Innovación Aplicada, Ejecución Profesional).
5. **Propósito y Visión**: Destacado visual para la declaración de la misión de la empresa.
6. **Servicios**: Tarjetas interactivas con *hover effects* detallando las áreas de trabajo (Desarrollo Web Enterprise, Cloud & DevOps, Mobile App Development).
7. **Footer (Pie de página)**: Enlaces de contacto, créditos y enlaces institucionales.

### Sistema de Diseño (Design System - `styles.css`)
El proyecto hace uso intensivo del nuevo motor de temas de Tailwind CSS v4:
- **Paleta de Colores Personalizada**: Se ha definido un tema corporativo cálido y orgánico.
  - `--color-brandyRose`: `#B29079` (Color primario / acento)
  - `--color-whiteBeige`: `#F6F5EC`
  - `--color-peachCream`: `#EFE7DA`
  - `--color-chalkBeige`: `#E1DACA`
  - `--color-textDark`: `#4A443D`
- **Tipografía**: Fuente principal *Inter* para una lectura limpia y profesional.
- **Modo Oscuro**: Implementado manualmente activando la variante `dark` al agregar la clase `dark` en el DOM superior (`@variant dark (&:where(.dark, .dark *));`).

## Conclusión
El código base es extremadamente limpio, utiliza las mejores prácticas de Angular (v21 + Signals) y Tailwind v4, sin abusar de dependencias externas. Se trata de un *Landing Page* estático de una sola página en términos de enrutamiento (Single Page Application orientada a scroll), altamente optimizada, visualmente pulida y lista para producción (responsiva y con soporte para dark mode).
