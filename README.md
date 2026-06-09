NASA NightLights Analysis Tool


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/31482af5-7b6b-4258-83c9-63b038a6d8be" />


Obviously, there will be several fixes to be made, and the code isn't clean, and you will find entities that appear to be false positives but are not always false positives. I consider the exercise very interesting for various levels of understanding, knowledge and technicalities.

As always, you can use the plain HTML locally 👋👋👋

To preview GitHub HTML files, use these services by pasting the links:

https://raw.githack.com/ (Tested / working)

Fast Link:

https://raw.githack.com/GiamMaBasedResearchers/NASA-NightLights-High-Res-Analysis/main/NASA%20NightLights.html

A lightweight, client-side web tool for analyzing high-resolution NASA FIRMS Nightlights imagery. Designed to run directly in the browser without server-side dependencies.
Features

    Manual Image Upload: Bypasses CORS and API key restrictions by allowing users to upload local PNG/JPG images directly from their computer. Uses URL.createObjectURL for efficient, zero-latency loading of high-resolution files.

    Synchronized Zoom & Pan:
        Zoom (Mouse Wheel): Applies a synchronized CSS transform to all 6 image grid cells. Supports zooming towards the cursor position up to 20x magnification for detailed pixel inspection.
        Pan (Mouse Drag): Calculates delta movements to reposition the view, allowing users to center specific observation zones across all analysis layers simultaneously.

    Dynamic Grid Layout: Features a configurable layout engine allowing users to switch between 3x2 (default), 2x3, and 1x6 grid arrangements to optimize screen real estate.

    Configurable Analysis: Includes adjustable parameters for pixel differentiation:
        Sensitivity (T): Threshold for detecting significant luminance changes (Zones ON/OFF).
        Brightness (L): Minimum luminance threshold to classify stable lights (Zones Fixed).


Usage

    Prepare your images: Download the desired Nightlight start and comparison images to your local machine.
    Upload: Click "Select Image A" and "Select Image B" to load the files.
    Analyze: Click the "Analyze" button to process the images at their native resolution (capped at 4K for performance).
    Inspect: 
        Use the Mouse Wheel on any image to zoom in on a specific area. All images will zoom in unison.
        Click and Drag to pan the view to center your region of interest.
    Layout: Use the "Grid Layout" dropdown to toggle between row and column arrangements.


Technical Details

    Grid System: Utilizes CSS Grid with dynamic grid-template-columns switching (repeat(3, 1fr), repeat(2, 1fr), etc.).
    Rendering: Logic runs on the main thread using the HTML5 Canvas API. getImageData is used for raw pixel manipulation to calculate luminance differences.
    Zoom Logic: Implements a coordinate-aware zoom formula:translateX = mouseX - (mouseX - currentTranslateX) * (newScale / oldScale)This ensures the point under the mouse cursor remains stationary during the zoom operation.



⚠️ Disclaimer

Disclaimer: The code is for educational, training, analysis, & security purposes, & is intended for understanding & knowledge. The authors assume no liability for the misuse of this tool or the data it visualizes. Always ensure you have permission to access and visualize telemetry data.

Credits

This code provide from: "GiamMa-based researchers SDR R&D IoT" | @GiammaIoT2 License

This project is provided for research and educational purposes.
