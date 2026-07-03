> ⚠️ **Version Reminder:** 
> The features and configurations described on this page are designed for **version 1.0.0 and above**. If v1.0.0 has not been officially released yet, these changes might not work perfectly in your current setup. Make sure to check this page often for updates!

## ✨ General Map Features

All maps in the library currently fully support the following configuration options:

*   **`background`**: Background color for map regions (e.g., `'#f0f0f0'`)
*   **`borders`**: Border color for region boundaries (e.g., `'#333333'`)
*   **`hoverColor`**: Color applied to regions when hovered (e.g., `'#d0e0ff'`)
*   **`size`**: Controls the rendered size of the map (e.g., `'lg'`)
*   **`showTooltip`**: Enables/disables the native browser popup showing the region's name on hover.

## 🏷️ `showLabels` Support Status

While the `showLabels` option is available in the API, some maps do not fully support it yet. 

If you set `showLabels` to `true` or `false` for the maps listed below, **you will see no change**. This happens because finding high-quality, open-source map data with accurate label coordinates is difficult, or the existing label values are incorrect and need to be manually checked and adjusted.

| Map | `showLabels` Support | Notes |
| :--- | :---: | :--- |
| **Iran** | ❌ Not Supported Yet | Label coordinates need verification and adjustment. |
| **USA** | ❌ Not Supported Yet | Finding accurate open-source label data is pending. |
| **World Map** | ❌ Not Supported Yet | Highly complex map; label placement requires careful tuning. |
| *All other maps* | ✅ Supported | Works as expected. |

## 🌍 Maps Available in v0.5.0

The following country maps are fully available and integrated into the CLI in version `0.5.0`:

1. 🇺🇸 **USA**
2. 🇩🇪 **Germany**
3. 🇮🇳 **India**
4. 🇮🇷 **Iran**
5. 🇳🇱 **Netherlands**
6. 🇫🇷 **France**
7. 🇦🇺 **Australia**
8. 🇧🇷 **Brazil**
9. 🇬🇧 **Great Britain** (GB)
10. 🇦🇫 **Afghanistan**

## 🚀 Roadmap & Upcoming Maps (v1.0.0)

The following maps are in line to be added for `v1.0.0`. *Please note that these plans might change in the future, so check this page often!*

### 📂 In the Repository (Not in CLI yet)
These maps exist in the source code but have not yet been added to the CLI installer:
*   🇧🇪 **Belgium**
*   🇪🇺 **Europe**

### 📋 Requested & Tracked as GitHub Issues
These maps are actively requested by the community and are tagged as `enhancement`, `good first issue`, and `help wanted` for the `v1` milestone:

*   🇨🇭 **Switzerland** — [Issue #9](https://github.com/homayounmmdy/svg-world-maps/issues/9)
*   🇵🇰 **Pakistan** — [Issue #7](https://github.com/homayounmmdy/svg-world-maps/issues/7)
*   🇯🇵 **Japan** — [Issue #6](https://github.com/homayounmmdy/svg-world-maps/issues/6)
*   🇮🇹 **Italy** — [Issue #5](https://github.com/homayounmmdy/svg-world-maps/issues/5)
*   🇨🇳 **China** — [Issue #4](https://github.com/homayounmmdy/svg-world-maps/issues/4)
*   🇸🇦 **Saudi Arabia** — [Issue #3](https://github.com/homayounmmdy/svg-world-maps/issues/3)
*   🇲🇽 **Mexico** — [Issue #2](https://github.com/homayounmmdy/svg-world-maps/issues/2)