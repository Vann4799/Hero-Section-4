# Neural Chrome - Hero Section

A stunning **3D liquid chrome neural web** hero section built with Vue 3, Vite, and WebGL 2.0 raymarching.

![Preview](preview.png)

## ✨ Features

- **Real-time Raymarching** - WebGL 2.0 fragment shader rendering
- **Liquid Chrome Material** - High-contrast reflective metal with sharp specular highlights
- **Organic 3D Grid** - Procedurally generated web pattern with smooth junctions
- **Domain Warping** - Organic flowing curves for natural appearance
- **Mouse Interaction** - Camera moves with mouse for parallax effect
- **Responsive Design** - Works on all screen sizes

## 🛠️ Tech Stack

- **Vue 3** - Composition API with TypeScript
- **Vite** - Fast development server
- **WebGL 2.0** - Hardware-accelerated graphics
- **GLSL** - Fragment shader for raymarching
- **Google Fonts** - Outfit font family

## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## 📁 Project Structure

```
herobg-3/
├── src/
│   ├── components/
│   │   └── GyroidChrome.vue  # WebGL raymarching component
│   ├── App.vue               # Main app with hero content
│   └── main.ts               # Entry point
├── preview.png               # Preview image
└── README.md
```

## 🎨 Shader Features

- **3D Voronoi Grid** - Generates organic cellular web structure
- **Smooth Minimum (smin)** - Blends wire junctions organically
- **Variable Thickness** - Wires have natural thickness variation
- **Studio Lighting** - High-contrast environment reflections
- **Fresnel Effect** - Metallic edge highlights
- **Depth Fog** - Creates atmospheric 3D depth

## 📝 License

MIT License - Feel free to use for your projects!

---

Made with ❤️ using Vue 3 + WebGL
