# Color Blindness Simulator

A professional accessibility testing tool that allows you to visualize how images appear to users with different types of color vision deficiencies.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Accessibility](https://img.shields.io/badge/WCAG-AA%20Compliant-success)

## ✨ Features

- **Real-time Color Blindness Simulation** - Instantly preview images with 5 different types of color vision deficiencies
- **Side-by-Side Comparison** - View original and simulated images simultaneously
- **Drag & Drop Upload** - Intuitive image upload with support for JPG, PNG, GIF, and WebP formats
- **Image Information** - View dimensions, file size, and format metadata
- **Download Results** - Export simulated images for further use
- **Professional Interface** - Clean, modern UI inspired by Figma, Linear, and Vercel
- **Fully Responsive** - Works seamlessly on desktop, tablet, and mobile devices
- **Accessible Design** - WCAG AA compliant with keyboard navigation and screen reader support

## 🎯 Color Vision Types Supported

1. **Normal Vision** - The way most people see colors
2. **Protanopia** - Red-blind ( inability to see red light )
3. **Deuteranopia** - Green-blind (most common form of color blindness)
4. **Tritanopia** - Blue-blind ( inability to see blue light )
5. **Achromatopsia** - Complete color blindness (monochromacy)

## 🚀 Getting Started

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/color-blindness-simulator.git
```

2. Navigate to the project directory:
```bash
cd color-blindness-simulator
```

3. Open `index.html` in your web browser:
```bash
# On macOS
open index.html

# On Windows
start index.html

# On Linux
xdg-open index.html
```

No build process or dependencies required - this is a pure HTML/CSS/JavaScript application.

## 💻 Usage

### Upload an Image

1. Click the upload area in the sidebar or drag and drop an image file
2. Supported formats: JPG, PNG, GIF, WebP
3. The image will appear in the preview panel

### Select Simulation Mode

1. Choose a color vision type from the sidebar
2. The preview will update automatically
3. Enable "Show comparison view" to see original vs simulated side-by-side

### Download Results

1. After uploading an image, click the "Download Result" button
2. The simulated image will be saved as a PNG file

## 🎨 Design Inspiration

This application draws design inspiration from:

- **Figma** - Professional design tool interface
- **Linear** - Clean, minimal aesthetic
- **Raycast** - Efficient command palette style
- **Vercel Dashboard** - Modern SaaS dashboard patterns
- **Apple Human Interface** - Premium feel and smooth interactions

## 🛠️ Technology Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS custom properties, grid, and flexbox
- **Vanilla JavaScript** - No frameworks, pure ES6+
- **Google Fonts** - Inter typeface for optimal readability
- **Lucide Icons** - Premium SVG icons

## 📐 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## ♿ Accessibility

This application is committed to accessibility:

- WCAG 2.1 AA compliant
- Keyboard navigation support
- ARIA labels and roles
- Focus indicators
- Screen reader friendly
- Sufficient color contrast ratios

## 🔬 How It Works

The simulation uses color matrix transformations to simulate how images appear to users with different types of color blindness. Each simulation mode applies a specific color transformation matrix that modifies the RGB values of pixels in the image based on scientific research into color perception.

### Color Blindness Simulation Matrices

The application uses industry-standard color transformation matrices:

- **Protanopia**: Red-green color blindness (missing red cones)
- **Deuteranopia**: Red-green color blindness (missing green cones)
- **Tritanopia**: Blue-yellow color blindness (missing blue cones)
- **Achromatopsia**: Complete color blindness (no color perception)

## 📱 Screenshots

### Desktop View
- Sticky header with glass morphism effect
- Left sidebar with all controls
- Large central preview panel
- Bottom information panel

### Tablet View
- Stacks vertically for optimal viewing
- Collapsible sidebar sections
- Responsive comparison view

### Mobile View
- Single column layout
- Touch-optimized controls
- Optimized spacing and typography

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Maintain clean, semantic HTML
- Follow CSS custom properties for consistency
- Keep JavaScript vanilla (no frameworks)
- Ensure accessibility standards are met
- Test across multiple browsers

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Color blindness simulation matrices based on research from [Machado et al.](http://www.inf.ufsc.br/~odair.hertz/Documents/Machado_2009_Computer_Graphics.pdf)
- Icons from [Lucide](https://lucide.dev/)
- Fonts from [Inter](https://rsms.me/inter/)
- Design inspiration from [Linear](https://linear.app/), [Figma](https://figma.com/), and [Vercel](https://vercel.com/)

## 📞 Support

If you encounter any issues or have questions:

- Open an issue on GitHub
- Check the documentation
- Review existing issues for solutions

## 🔮 Future Enhancements

- [ ] Zoom controls for image preview
- [ ] Additional color blindness types
- [ ] Batch image processing
- [ ] Custom simulation adjustments
- [ ] Image history/favorites
- [ ] Export comparison as PDF
- [ ] API for developers
- [ ] Browser extension version

---

Built with ❤️ for accessibility and inclusive design.