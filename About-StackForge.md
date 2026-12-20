# StackForge

**Turn 3D models into 2D pixel art.**

StackForge is a free, browser-based tool that converts 3D models into 2D pixel-art sprite stacks and spritesheets. It is designed for game developers who want to create detailed pixel-art assets from existing 3D models without manually drawing every sprite.

Instead of creating sprites from scratch, simply upload a 3D model, configure your camera and pixel-art settings, and let StackForge generate the sprites for you.

Whether you're making a top-down game, an isometric RPG, or a 2.5D game, StackForge helps turn your 3D assets into usable 2D game assets.

## What is StackForge?

StackForge uses a technique called **Sprite Stacking**.

Sprite stacking is a technique where multiple 2D images are placed on top of each other to create the appearance of a 3D object.

StackForge takes a 3D model, divides it into horizontal layers, renders each layer as a 2D image, converts those images into pixel art, and arranges them into a spritesheet.

These individual images can then be combined in a game engine to reconstruct the appearance of the original 3D model.

## Features

### 1. 3D Model to Pixel Art

Upload a 3D model and convert it into pixel-art images.

StackForge uses the original model's geometry, materials, textures and lighting to generate the sprites.

### 2. Top-Down Sprite Stacking

Generate horizontal sprite layers using a top-down orthographic camera.

This is useful for creating assets for top-down games and other 2D environments.

### 3. Isometric Sprite Stacking

Generate sprite stacks from an isometric camera angle.

Customize the camera's azimuth, elevation and zoom to achieve the desired perspective.

### 4. Eight-Directional Isometric Generation

Generate sprites for all eight directions automatically:

- North
- North-East
- East
- South-East
- South
- South-West
- West
- North-West

This is especially useful for creating characters and objects for isometric games where characters need to face different directions.

### 5. Interactive 3D Viewport

Preview your uploaded model in an interactive 3D viewport.

Rotate, zoom and adjust the camera directly. Camera settings automatically synchronize with viewport changes.

### 6. Customizable Sprite Generation

Adjust different generation settings, including:

- Number of horizontal slices.
- Render resolution.
- Camera angle and zoom.
- Pixel-art resolution.
- Supersampling.
- Slice overlap.
- Pixel snapping.
- Layer alignment.
- Reconstruction settings.

These options help you control the appearance and quality of the generated sprites.

### 7. Sprite Stack Reconstruction

Preview the generated 2D layers combined into a reconstructed sprite stack.

Inspect the result and check how closely it resembles the original 3D model.

### 8. Spritesheet Export

Export your generated sprites as spritesheets.

Organize directional sprites into separate or combined sheets and export the accompanying JSON metadata containing information about the generated layers and their positions.

## How to Use StackForge

**Step 1 – Upload a 3D Model**

Import your 3D model into StackForge.

**Step 2 – Choose a Projection**

Select the projection you want:

- Top-Down
- Isometric
- Custom Camera Angle

**Step 3 – Configure Generation Settings**

Adjust the number of slices, resolution, camera angle, pixel-art settings and other available options.

**Step 4 – Choose Directions**

For isometric assets, choose between generating a single direction or all eight directions.

**Step 5 – Generate Sprites**

Start the generation process. StackForge will render the horizontal slices and process them into pixel-art images.

**Step 6 – Preview the Reconstruction**

Inspect the generated slices, spritesheets and reconstructed sprite stack.

**Step 7 – Export**

Export your final spritesheets and JSON metadata for use in your game development projects.

## Who Is It For?

StackForge is useful for:

- Indie game developers.
- Pixel artists.
- 2D and 2.5D game developers.
- Isometric game developers.
- Developers experimenting with sprite stacking.
- Anyone who wants to convert 3D assets into 2D pixel-art game assets.

## Technology

StackForge is built using web technologies and 3D rendering tools.

- React
- TypeScript
- Three.js
- Vite
- HTML Canvas

## Project Goal

The goal of StackForge is to make sprite stacking easier and more accessible.

Creating detailed multi-directional pixel-art assets manually can take a lot of time. StackForge aims to simplify that process by allowing developers to use existing 3D models as the starting point for generating 2D game assets.

**Upload a model. Generate the sprites. Build your game.**

## License

Add your chosen open-source license here before publishing the project.Welcome to the SpriteaStackingGenerator wiki!
