# AKANI STUDIO Portfolio

A dark-themed portfolio website for AKANI STUDIO with WebGL liquid background effects, multi-language support, and responsive design.

## Features

- Dark theme with grunge aesthetic
- Multi-language support (Portuguese/English)
- WebGL liquid canvas background with mouse interaction
- Responsive image gallery with modal popup
- Parallax text movement effects
- Keyboard navigation shortcuts
- Mobile-responsive design

## Installation & Setup

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

The application will be available at `http://localhost:5000`

## Adding Images

To add new project images:

1. Place your images in the `public/assets/projects/` directory
2. Name them with numbers (e.g., `4.png`, `5.jpg`, etc.)
3. The GalleryImage component will automatically try different formats (.png → .jpg → .webp)

## Keyboard Shortcuts

- `L` - Toggle language (Portuguese/English)
- `P` - Toggle between About and Projects sections  
- `Esc` - Close modal or mobile menu

## Scripts

- `npm start` - Start development server
- `npm run build` - Build for production
- `npm test` - Run tests

## Exporting from Replit

To download the project as a ZIP file:

1. Open the Shell in Replit
2. Run: `zip -r akani-studio.zip . -x "node_modules/*" ".git/*"`
3. Download the generated ZIP file

## Project Structure

