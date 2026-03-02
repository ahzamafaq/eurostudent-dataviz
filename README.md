# Student Housing Cost Visualization

An interactive data visualization exploring the impact of housing costs on student life across 25+ European countries. Features physics-based animations, interactive charts, and geographic visualizations.

![Project Preview](https://img.shields.io/badge/Status-Live-success)
![License](https://img.shields.io/badge/License-MIT-blue)

## 🚀 Quick Start

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, or Edge)
- A local web server (Python, Node.js, or any HTTP server)

### Running the Project

#### Option 1: Python (Recommended)
```bash
# Navigate to the project directory
cd Viz4GE

# Start a simple HTTP server
# Python 3:
python -m http.server 8000

# Python 2:
python -m SimpleHTTPServer 8000
```

#### Option 2: Node.js
```bash
# Install http-server globally (first time only)
npm install -g http-server

# Navigate to project directory
cd Viz4GE

# Start server
http-server -p 8000
```

#### Option 3: VS Code Live Server
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Accessing the Application
Open your browser and navigate to:
```
http://localhost:8000/index.html
```

## 📋 Features

### Interactive Visualizations
- **Physics Bubble Chart**: Countries represented as falling, interactive bubbles
  - Size = Housing Cost
  - Color = Performance Index
  - Click to explore details

- **Dynamic Metrics Dashboard**: Auto-updating country statistics
- **Interactive Map**: GeoJSON-powered country highlighting
- **10+ Chart Types**: Radar, scatter, bar, doughnut, polar, line, bubble charts
- **Country Detail Overlay**: In-depth stats with interactive map

### Key Interactions
1. **Click any bubble** to select a country
2. **View automatic overlay** with map and detailed statistics
3. **Charts update** to highlight selected country
4. **Hover tooltips** for detailed information
5. **Click × button** to close overlay

## 🛠️ Technology Stack

- **P5.js** - Creative coding framework for bubble visualization
- **Matter.js** - 2D physics engine for realistic bubble behavior
- **Chart.js** - Interactive, responsive charts
- **Leaflet.js** - Interactive maps with OpenStreetMap tiles
- **Vanilla JavaScript** - No framework dependencies
- **CSS3** - Modern styling with animations

## 📊 Data Sources

All data sourced from [Eurostudent Database](https://database.eurostudent.eu/):
- Student Happiness (5-point scale)
- Housing Costs (monthly rent in €)
- Work/Study Hours (per week)
- Mental Health (WHO-5 scale, 0-100)
- Performance Index (academic metrics)

## 📁 Project Structure

```
Viz4GE/
├── index.html          # Main HTML structure
├── style.css           # Styling and layout
├── data.js            # Student data and country coordinates
├── sketch.js          # P5.js physics visualization
├── charts.js          # Chart.js interactive charts
├── background.js      # Animated background effects
└── README.md          # This file
```

## 🎨 Design Highlights

- **Dark Theme**: Modern navy background with vibrant accent colors
- **Whimsical Physics**: Real gravity and collision simulation
- **Responsive Design**: Adapts to different screen sizes
- **Smooth Animations**: Fluid transitions and interactions
- **Rich Tooltips**: Context-aware information on hover

## 🔧 Troubleshooting

### Charts Not Displaying
- Ensure you're running the project through a web server (not file:// protocol)
- Check browser console for errors (F12)
- Verify all library CDN links are accessible

### Map Not Loading
- Check internet connection (map tiles require external resources)
- Verify Leaflet.js CDN is accessible
- Try refreshing the page (Ctrl+F5 or Cmd+Shift+R)

### Bubbles Not Falling
- Clear browser cache and reload
- Check that P5.js and Matter.js libraries loaded correctly
- Look for JavaScript errors in console

## 🌐 Browser Compatibility

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ⚠️ Internet Explorer not supported

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this project and submit pull requests with improvements!

## 📧 Contact

For questions or feedback, please open an issue in the repository.

---

**Enjoy exploring the data!** 🎓📊
