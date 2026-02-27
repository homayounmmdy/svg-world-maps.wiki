# 🗺️ Optional Maps

> Keep your bundle small. Add heavy maps only when you need them.

> 💡 **v0.3.0+**: The Afghanistan map (and future large maps) are now **optional**. The default install includes only the world map. Add optional maps on-demand with one command.


## 🚀 How to Add an Optional Map (e.g., Afghanistan)

### Step 1: Install the map file via CLI

Run this in your project root:

```bash
npx add-map afghanistan
```

✅ This downloads the map data to your project:
```
your-project/
├── src/
│   └── maps/
│       └── AF.ts
```

### Step 2: Register the map in your code

Before using the map, register its data:

```js
// JavaScript / TypeScript
import { registerMapData, createMap } from 'svg-world-maps';
import afghanistanData from './src/maps/AF';

registerMapData('afghanistan', afghanistanData);

// Now you can create the map
const map = createMap('afghanistan', {
  background: '#f0f0f0',
  borders: '#333',
  size: 'lg'
});
```

### Step 3: Use it anywhere

Once registered, use `createMap('afghanistan')` just like the built-in `world` map:

#### Vanilla JS
```js
document.getElementById('map-container').innerHTML = map;
```

#### React
```jsx
<div dangerouslySetInnerHTML={{ __html: map }} />
```

#### Vue 3
```vue
<div v-html="map" />
```

#### Svelte
```svelte
{@html map}
```

## 🔁 Registering Multiple Optional Maps

Need more than one? Register each one:

```js
import { registerMapData } from 'svg-world-maps';
import afData from './src/maps/AF';
import usData from './src/maps/US'; 

registerMapData('afghanistan', afData);
registerMapData('United States', usData);

// Use either:
const afMap = createMap('afghanistan');
const usData = createMap('United States');
```

## ⚠️ Common Errors & Fixes

<details>
<summary><strong>"Map type 'afghanistan' not found in registry"</strong></summary>

**Cause**: You called `createMap('afghanistan')` before registering it.

**Fix**:
1. Run `npx add-map afghanistan` (if you haven't)
2. Import and register the data (see Step 2 above)
3. Ensure registration runs **before** any `createMap()` call

✅ Correct order:
```js
import { registerMapData, createMap } from 'svg-world-maps';
import afData from './src/maps/AF';

registerMapData('afghanistan', afData); // ← register FIRST
const map = createMap('afghanistan');   // ← then use
```
</details>

<details>
<summary><strong>"Cannot find module './src/maps/AF'"</strong></summary>

**Cause**: The map file wasn't downloaded or the import path is wrong.

**Fix**:
1. Run `npx add-map afghanistan` again
2. Verify the file exists at `src/maps/AF.ts` 
3. Adjust your import path if your folder structure differs:
   ```js
   // If your maps are in a different location:
   import afData from '@/maps/AF'; // using alias
   // or
   import afData from '../maps/AF'; // relative path
   ```
</details>

<details>
<summary><strong>"registerMapData is not a function"</strong></summary>

**Cause**: You're using an older version of `svg-world-maps`.

**Fix**: Update to v0.3.0 or later:
```bash
npm install svg-world-maps@latest
# or
yarn upgrade svg-world-maps@latest
```
</details>

## 🧹 Removing an Optional Map

Don't need Afghanistan anymore? Remove it to shrink your bundle:

1. Delete the map file:
   ```bash
   rm src/maps/AF.ts 
   ```

2. Remove the registration code from your app.

3. (Optional) Re-run your bundler's build to confirm size reduction.

> 💡 The `npx add-map` command is idempotent , running it again just re-downloads the file. No cleanup needed unless you want to remove the map.


## 🌍 Which Maps Are Optional?

As of **v0.3.0**:

| Map Name | CLI Command | Status |
|----------|-------------|--------|
| `world` | *(built-in)* | ✅ Included by default |
| `afghanistan` | `npx add-map afghanistan` | 🔁 Optional |

More detailed country maps will be added as optional in future releases. Watch the [Releases page](https://github.com/homayounmmdy/svg-world-maps/releases) for updates.