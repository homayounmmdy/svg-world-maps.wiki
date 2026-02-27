# 🗺️ Getting Started with svg-world-maps

> Get your first SVG map running in under a minutes. Zero build tools required.

> 💡 **v0.3.0 Update:** Afghanistan map is now optional to keep your bundle small . [Learn how to add optional maps →](./Optional-Maps)

## 📦 Prerequisites

| Requirement | Version | Why |
|-------------|---------|-----|
| Node.js | 16+ | For npm/yarn/pnpm installation |
| Package Manager | Any | npm, yarn, or pnpm |
| JavaScript Project | Any | React, Vue, Svelte, or vanilla JS |

> 💡 **No framework? No problem!** This library outputs plain SVG strings that work anywhere , just insert with `innerHTML`, `v-html`, or `{@html}`.

## ⬇️ Installation

```bash
# Using npm
npm install svg-world-maps

# Using yarn
yarn add svg-world-maps

# Using pnpm
pnpm add svg-world-maps
```

✅ That's it! Zero dependencies installed. 🎉

## ✨ Your First Map

### Vanilla JavaScript
```js
import { createMap } from "svg-world-maps";

// Create a world map
const worldMap = createMap("world");

// Insert into your HTML
document.getElementById("map-container").innerHTML = worldMap;
```

### React
```jsx
import { createMap } from "svg-world-maps";

function App() {
  const worldMap = createMap("world", { 
    background: "#e6f3ff", 
    borders: "#2c3e50" 
  });
  
  return (
    <div dangerouslySetInnerHTML={{ __html: worldMap }} />
  );
}
```

### Vue 3
```vue
<script setup>
import { createMap } from "svg-world-maps";

const worldMap = createMap("world", { 
  background: "#e6f3ff", 
  borders: "#2c3e50" 
});
</script>

<template>
  <div v-html="worldMap" />
</template>
```

### Svelte
```svelte
<script>
import { createMap } from "svg-world-maps";

const worldMap = createMap("world", { 
  background: "#e6f3ff", 
  borders: "#2c3e50" 
});
</script>

{@html worldMap}
```

## 🎨 Customize Your Map

The `createMap()` function accepts an optional `options` object:

```ts
createMap(mapType: string, options?: MapOptions): string
```

### Common Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `background` | `string` | `"#f0f0f0"` | Map fill color (any valid CSS color) |
| `borders` | `string` | `"#333333"` | Country/state border stroke color |
| `size` | `string \| number` | `"lg"` | Preset size (`"xs"`–`"4xl"`) or custom scale factor |

### Quick Examples

```ts
// 🌙 Dark theme world map
createMap("world", { 
  background: "#1a1a2e", 
  borders: "#4a4a6a", 
  size: "xl" 
});

// 🇦🇫 Afghanistan at 50% scale (requires optional map setup)
createMap("afghanistan", { 
  background: "#27ae60", 
  borders: "#ffffff", 
  size: 0.5 
});

// 🎨 Transparent background for overlay use
createMap("world", { 
  background: "transparent", 
  borders: "#2c3e50" 
});
```

> ⚠️ **Warning:** Using `createMap("afghanistan")` without registering it first? You'll get a helpful error with setup instructions. [See how to enable optional maps →](./Optional-Maps)

## 📏 Understanding Size Options

### Preset Sizes

| Preset | Scale | Best For |
|--------|-------|----------|
| `"xs"` | 0.25x | Thumbnails, mobile nav |
| `"sm"` | 0.5x | Sidebar widgets, cards |
| `"md"` | 0.75x | Modals, content blocks |
| `"lg"` | 1x | **Default** — standard content areas |
| `"xl"` | 1.5x | Hero sections, featured content |
| `"2xl"`–`"4xl"` | 2x–3x | Full-screen displays, print |

### Custom Scale Factors

Need precise control? Pass a number:

```ts
// Exactly 33% size
createMap("world", { size: 0.33 });

// 125% size for emphasis
createMap("world", { size: 1.25 });

// Responsive: scale based on container
const containerWidth = 800;
const baseWidth = 2000; // world map base width
const scale = containerWidth / baseWidth;
createMap("world", { size: scale });
```

💡 **Pro Tip**: Combine with CSS for responsive behavior:
```css
.map-container svg {
  max-width: 100%;
  height: auto;
  display: block;
}
```

## 🔍 What You're Actually Getting

`createMap()` returns a **plain SVG string** , no framework magic:

```html
<svg xmlns="http://www.w3.org/2000/svg" 
     height="857" 
     width="2000" 
     viewBox="0 0 2000 857" 
     preserveAspectRatio="xMidYMid meet">
  
  <path d="M100,50 L200,100 ..." 
        id="US" 
        name="United States" 
        fill="#f0f0f0" 
        stroke="#333333" />
  <!-- More path elements for each country -->
</svg>
```

### Why This Matters

✅ **Framework agnostic** — Insert anywhere with `innerHTML`, `v-html`, `{@html}`, etc.  
✅ **Zero runtime overhead** — It's just a string; no virtual DOM or reactivity cost  
✅ **Easy to style further** — Target paths with CSS:
```css
svg path[id="US"] { 
  transition: fill 0.2s ease; 
}
svg path[id="US"]:hover { 
  fill: #3498db; 
  cursor: pointer;
}
```
✅ **Tree-shakeable** — Unused maps/code are automatically removed by modern bundlers  