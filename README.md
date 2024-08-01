# Route to Roots

This is a demo project to showcase how to use the `ol-react` library for building interactive maps in React. It uses [OpenLayers](https://openlayers.org/) and provides basic features like switching base maps, zoom controls, feature info overlays, and image sliders.

## Features

- Display vector and tile layers using OpenLayers in React.
- Switch between default and satellite base maps.
- Zoom in/out and fit to layer extent.
- Click on map features to view info and images from Wikipedia.
- Simple UI using [Radix UI](https://www.radix-ui.com/themes).

## Getting Started

1. **Install dependencies:**
   ```sh
   npm install
   ```

2. **Run the development server:**
   ```sh
   npm run dev
   ```
   
## Showcase

Here’s a quick demo of the app in
![Demo GIF](support_shots/demo.gif)

## Folder Structure

- `src/components/` – UI components (map controls, overlays, etc.)
- `src/library/olReact/` – React wrappers for OpenLayers (map, layers, controls, interactions)
- `src/constants.ts` – Map configuration and constants

## Notes

- This is just a demo and not a polished product.
- The code is meant to help you get started with `ol-react` and OpenLayers in React.

## License

MIT