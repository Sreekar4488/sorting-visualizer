# PlaySorts: Sorting Algorithm Visualizer

An interactive, premium sorting algorithm visualizer built with HTML, CSS (Bootstrap), and JavaScript. It renders real-time array updates, comparisons, and swaps to visualize how different sorting algorithms operate.

## Features

- **Interactive Settings**:
  - **List Size Slider**: Adjust array sizes up to 2000 items.
  - **Delay Speed Slider**: Dynamically speed up or slow down visual swaps from 0ms to 1000ms.
- **Algorithms Supported**:
  - Bubble Sort
  - Insertion Sort
  - Quick Sort
  - Merge Sort
  - Selection Sort
  - Heap Sort
- **Complexity Details**: Displays time and space complexities (best, average, worst) for each algorithm in real-time.

## Running Locally

To run this project locally:

1. Clone or download this repository.
2. Open `index.html` directly in your browser, or run a simple local server:
   ```bash
   # If you have Node.js / npx installed:
   npx http-server -p 8080
   
   # Or using Python:
   python -m http.server 8080
   ```
3. Visit `http://localhost:8080` in your web browser.

## Deployment

This repository is optimized for root-level deployments (e.g., GitHub Pages or Netlify). Because `index.html` is located at the root of the project, it will run correctly without 404 Page Not Found errors:

### Deploy to GitHub Pages
1. Push this folder to a GitHub repository.
2. Go to **Settings > Pages** in your repository.
3. Select the branch (e.g. `main`) and folder `/ (root)`.
4. Click **Save** and wait for deployment.

### Deploy to Netlify
- **Drag & Drop**: Drag this root directory directly into the Netlify dropzone.
- **Git Integration**: Connect your GitHub repository to Netlify and leave the build command and publish directory empty.
