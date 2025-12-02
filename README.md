# 🌸 SakuraCraft

A voxel-based browser game with cherry blossom aesthetics, built with vanilla JavaScript and Canvas.

## Features

- **Procedural World Generation**: Explore a unique world with hills, water bodies, trees, and structures
- **Building System**: Place and break blocks including grass, dirt, stone, wood, bricks, and more
- **Inventory & Crafting**: Manage items across hotbar and inventory slots
- **Survival Elements**: Defend against pest birds, collect ritual items, complete the Omamori blessing
- **Graphics Options**: Adjust brightness, color filters, render distance, shadows, and more
- **Cherry Blossom Theme**: Beautiful pink trees with falling petal particles

## Installation

```bash
npm install sakuracraft
```

Or include via CDN:
```html
<script src="https://unpkg.com/sakuracraft/dist/sakuracraft.umd.js"></script>
```

## Usage

### ES Modules

```javascript
import SakuraCraft from 'sakuracraft';

// Create game instance
const game = new SakuraCraft();

// Initialize with options
game.init({
  container: document.body,  // Where to inject game HTML
  trigger: '#playButton'      // Element that starts the game
});

// Or start manually
game.start();
```

### Script Tag

```html
<script src="sakuracraft.umd.js"></script>
<script>
  const game = new SakuraCraft();
  game.init({ trigger: '#playButton' });
</script>
```

### Auto-Init

```html
<script src="sakuracraft.umd.js" data-auto-init data-trigger="#playButton"></script>
```

## Controls

| Key | Action |
|-----|--------|
| WASD | Move |
| SPACE | Jump / Swim up |
| SHIFT | Swim down |
| Q | Drop item |
| R | Ritual interaction |
| E | Open inventory |
| SCROLL | Change hotbar slot |
| LEFT CLICK | Break block |
| RIGHT CLICK | Place block / Use item |
| ESC | Pause game |
| \` | Toggle debug console |

## API

### SakuraCraft Class

```javascript
const game = new SakuraCraft();

// Initialize
game.init(options);

// Control
game.start();
game.stop();
game.pause();
game.resume();

// Properties
game.isActive;     // Boolean - is game running
game.isPaused;     // Boolean - is game paused
game.settings;     // Object - graphics settings
game.getStats();   // Object - game statistics
game.engine;       // Object - raw game engine access
```

### Configuration Options

```javascript
game.init({
  container: HTMLElement | string,  // Container for game (default: document.body)
  trigger: HTMLElement | string     // Element that triggers game start
});
```

## Development

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Lint code
npm run lint
```

## Building & Deployment

The project uses Vite for building. After running `npm run build`, the output will be in the `dist/` folder:

- `sakuracraft.es.js` - ES Module build
- `sakuracraft.umd.js` - UMD build for script tags
- `assets/` - CSS and other assets

### GitHub Pages Deployment

See `.github/workflows/deploy.yml` for automatic deployment configuration.

## Project Structure

```
sakuracraft/
├── src/
│   ├── index.js              # Main entry point
│   ├── game/
│   │   └── SakuraCraftGame.js  # Core game engine
│   ├── styles/
│   │   └── game.css          # Game styles
│   └── templates/
│       └── game.html         # Game HTML structure
├── public/                   # Static assets
├── dist/                     # Build output
├── index.html               # Development demo
├── package.json
├── vite.config.js
└── README.md
```

## License

MIT

## Credits

Built with ❤️ and 🌸
