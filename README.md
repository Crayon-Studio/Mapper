🗺️ Mapper

A fast, modern Minecraft map art generator built for the newest versions of Minecraft.
Mapper turns any image into survival-ready or creative Minecraft map art directly in your browser. Designed with a clean, dark-mode split-screen interface and zero backend overhead, it gives builders instant live previews, up-to-date block palettes, and one-click schematic exports.

✨ Features

• Up-to-Date Version Support: Full block palettes and map color IDs updated for the latest Minecraft releases, with version filtering so you only use blocks available on your server or world.
• Real-Time Split-Screen Preview: Tweak settings and see your map art update instantaneously side-by-side before exporting.
• 2D Flat & 3D Staircasing: Toggle between flat builds or 3D staircased shading (Classic and Valley modes) to unlock 3× the color depth.
• Advanced Dithering: Smooth out gradients and harsh color bands using algorithms like Floyd–Steinberg dithering.
• Multi-Map Stitching: Scale projects from a single 1×1 (128×128) map up to massive multi-map murals, with options to export as one unified build or split into individual 1×1 schematics.
• Smart Block Selection & Presets: Filter blocks using survival-friendly presets (e.g., carpets, terracotta, concrete, wool) or toggle individual blocks on and off when multiple blocks share the same map color.
• Builder Helpers: Automatic northern noobline generation for accurate height-based shading and a live material calculator showing exact block and stack counts.
• 100% Client-Side Exports: Generate .nbt, .litematic, .schem, or raw map.dat files directly in your browser with no server uploads required.

🚀 Getting Started


Prerequisites

• A modern web browser (Chrome, Firefox, Safari, Edge)
• Optional: A local web server (like VS Code Live Server, npx serve, or Python http.server) for local development.

Running Locally

1. Clone the repository:bash
git clone https://github.com
cd mapper
Use code with caution.
2. Open the project:
Serve the root directory using any static file server:bash
npx serve .
Use code with caution.
Then open the local URL shown in your terminal (usually http://localhost:3000).

🛠️ How to Use

1. Upload an Image: Drag and drop or select any image file (.png, .jpg, .webp).
2. Configure Map Settings:
	• Select your target Minecraft Version.
	• Set your Grid Size (e.g., 1×1 for 128×128 blocks, 2×2 for 256×256 blocks).
	• Choose between 2D Flat or 3D Staircased mode.
	• Pick a Dithering method to fine-tune image detail.
3. Customize Your Palette: Use quick presets or manually toggle specific blocks to match what you have in storage.
4. Check Materials: Review the Material List panel to see exact block and shulker/stack counts.
5. Export: Download your .litematic, .schem, .nbt, or map.dat file and load it into your world or Litematica mod.

🧱 Tech Stack

• Frontend: HTML5, CSS3, Vanilla JavaScript (ES Modules)
• Rendering: HTML5 Canvas API for fast pixel-to-palette matching and dithering
• Textures: Block textures fetched via jsDelivr (minecraft-assets)
• File Serialization: Client-side NBT binary generation via NBTify

 Roadmap

• [ ] Custom palette saving and sharing via URL/JSON
• [ ] Custom color adjustments (brightness, contrast, saturation sliders)
• [ ] Desktop & offline PWA packaging
• [ ] Direct Bedrock Edition .mcstructure export
 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request if you want to help add new Minecraft block updates or export formats.

 License

Distributed under the PolyForm Noncommercial  License. See LICENSE for more information.
Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
