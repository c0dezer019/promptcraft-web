# PromptCraft Web

Professional AI Prompt Engineering Suite - Web Application

## Overview

PromptCraft Web is a browser-based prompt engineering tool for AI image and video generation. Craft precise prompts for multiple AI platforms including Sora, Veo, DALL-E, Grok, Midjourney, and Stable Diffusion (ComfyUI/A1111).

**Live Demo:** [https://c0dezer019.github.io/promptcraft-web](https://c0dezer019.github.io/promptcraft-web)

## Features

- 🎬 **Video Generation**: Sora and Veo prompt builders
- 🎨 **Image Generation**: DALL-E, Grok, Midjourney, and Stable Diffusion
- 🔧 **ComfyUI Support**: Visual workflow builder with node templates
- 🌓 **Dark Mode**: Eye-friendly interface
- 📱 **Responsive**: Works on desktop, tablet, and mobile
- 💾 **Export**: Save prompts as markdown, JSON, or workflow files
- 🎯 **Modifier Tags**: Organized categories for quick prompt enhancement
- 🚀 **No Installation**: Runs entirely in your browser

## Installation

```bash
# Clone the repository
git clone https://github.com/c0dezer019/promptcraft-web.git
cd promptcraft-web

# Install dependencies
npm install

# Start development server
npm run dev
```

## Usage

### Development

```bash
npm run dev      # Start dev server at localhost:3000
npm run build    # Build for production
npm run preview  # Preview production build
```

### Deployment

```bash
npm run deploy   # Deploy to GitHub Pages
```

## Supported AI Platforms

### Video Generation
- **Sora** (OpenAI) - Text-to-video generation
- **Veo** (Google) - High-quality video synthesis

### Image Generation
- **DALL-E** (OpenAI) - Natural language image generation
- **Grok** (xAI) - Image generation with unique style
- **Midjourney** - Artistic image generation
- **Stable Diffusion** - Open-source image generation
  - ComfyUI workflows
  - Automatic1111 (A1111) parameters

## Project Structure

```
promptcraft-web/
├── src/
│   ├── App.jsx          # Main application component
│   ├── main.jsx         # Entry point
│   └── index.css        # Global styles
├── index.html           # HTML template
├── vite.config.js       # Vite configuration
├── tailwind.config.js   # Tailwind CSS configuration
└── package.json         # Dependencies and scripts
```

## Technologies

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first CSS framework
- **Lucide React** - Icon library
- **@promptcraft/ui** - Shared component library

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## Related Projects

- **[promptcraft-ui](https://github.com/c0dezer019/promptcraft-ui)** - Shared UI component library
- **[promptcraft-desktop](https://github.com/c0dezer019/promptcraft-desktop)** - Desktop app with advanced features and local storage

## Desktop Version

For advanced features like:
- SQLite database for persistent storage
- Job queue management
- Native file system access
- System tray integration

Check out **[PromptCraft Desktop](https://github.com/c0dezer019/promptcraft-desktop)**

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT © PromptCraft

## Support

- **Issues**: [GitHub Issues](https://github.com/c0dezer019/promptcraft-web/issues)
- **Documentation**: See [promptcraft-ui](https://github.com/c0dezer019/promptcraft-ui) for component docs
