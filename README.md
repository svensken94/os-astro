# macOS Desktop - Astro Window System

A fully functional OS-like window management system built with Astro, featuring beautiful macOS-inspired design with glassmorphism effects.

## 🎨 Features

- **Window Management**: Drag, resize, minimize, maximize, and close windows
- **macOS Design**: Authentic macOS visual style with glassmorphism effects
- **Interactive Dock**: Bottom dock with app icons that control window visibility
- **Menu Bar**: Top menu bar with live clock and system menu
- **Multiple Windows**: Pre-configured with 5 demo windows (Finder, Safari, Messages, Photos, Music)
- **Z-Index Management**: Click windows to bring them to front
- **Smooth Animations**: Beautiful transitions and hover effects

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🎯 Usage

### Window Controls

- **Red button**: Close window
- **Yellow button**: Minimize window
- **Green button**: Maximize/restore window
- **Title bar**: Drag to move window
- **Bottom-right corner**: Drag to resize window

### Dock

- Click on dock icons to show/hide corresponding windows
- Active windows show a dot indicator below the icon
- Hover effect with smooth bounce animation

### Creating New Windows

To add a new window, edit `src/pages/index.astro`:

```astro
<Window 
  title="My Window" 
  id="window-6" 
  initialX={100} 
  initialY={100} 
  width={500} 
  height={400}
>
  <!-- Your content here -->
</Window>
```

Add a corresponding dock item:

```typescript
const dockItems = [
  // ... existing items
  { id: 'window-6', label: 'My App', icon: '🎨' },
];
```

## 🏗️ Project Structure

```
/
├── public/             # Static assets
├── src/
│   ├── components/
│   │   ├── Window.astro      # Window component
│   │   ├── Dock.astro        # Dock component
│   │   ├── Desktop.astro     # Desktop background
│   │   └── MenuBar.astro     # Top menu bar
│   └── pages/
│       └── index.astro       # Main page with window system
├── astro.config.mjs    # Astro configuration
├── package.json
└── tsconfig.json       # TypeScript configuration
```

## 🎨 Customization

### Desktop Background

Edit `src/components/Desktop.astro` to change the gradient background:

```css
background: linear-gradient(135deg, #your-color-1 0%, #your-color-2 100%);
```

### Window Appearance

Modify `src/components/Window.astro` styles to customize:
- Border radius
- Backdrop blur amount
- Shadow effects
- Titlebar colors

### Dock Position & Size

Edit `src/components/Dock.astro` to adjust:
- Position (bottom, left, right)
- Icon size
- Spacing between icons
- Background opacity

## 🛠️ Technologies

- **Astro**: Static site generator
- **TypeScript**: Type-safe JavaScript
- **CSS**: Modern CSS with backdrop-filter and glassmorphism
- **Vanilla JavaScript**: Window management logic

## 📝 License

MIT

## 🙏 Credits

Designed to mimic macOS Big Sur/Monterey/Ventura aesthetic with modern web technologies.
