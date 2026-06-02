# Vista Gráfica de Arquitectura

```mermaid
graph TD
    %% Estilos de Nodos
    classDef framework fill:#dd0031,stroke:#fff,stroke-width:2px,color:#fff;
    classDef styling fill:#38bdf8,stroke:#fff,stroke-width:2px,color:#fff;
    classDef component fill:#10b981,stroke:#fff,stroke-width:2px,color:#fff;
    classDef view fill:#f59e0b,stroke:#fff,stroke-width:2px,color:#fff;

    A[DevGravityWeb] --> B(Angular 21):::framework
    A --> C(Tailwind CSS v4):::styling
    A --> D(Lucide Angular)
    
    B --> E[Standalone Component: App]:::component
    E --> F[Signals: darkMode, mobileMenuOpen]
    E --> G[effect: DOM manipulation for dark mode]
    
    E --> H[app.html - UI Template]:::view
    H --> I(Navbar & Drawer Móvil)
    H --> J(Hero Section)
    H --> K(Historia)
    H --> L(Pilares)
    H --> M(Propósito y Visión)
    H --> N(Servicios)
    H --> O(Footer)
    
    C --> P[styles.css]
    P --> Q[Paleta: BrandyRose, WhiteBeige...]
    P --> R[Fuente: Inter]
    P --> S[Dark Mode Variant]
```
