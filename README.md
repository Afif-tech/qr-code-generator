# 🎨 QR Code Generator

A beautiful, simple, and fast URL to QR Code converter with auto-expiry feature. Generate QR codes instantly, download them, and watch them automatically disappear after 3 minutes - no databases required!

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ Features

- 🚀 **Instant Generation** - Convert any URL to QR code in milliseconds
- 📥 **Download as PNG** - Save your QR codes locally
- ⏱️ **Auto-Expiry** - QR codes automatically disappear after 3 minutes
- 🎨 **Beautiful UI** - Modern gradient design with smooth animations
- ✅ **URL Validation** - Ensures only valid URLs are processed
- 📱 **Responsive Design** - Works perfectly on all devices
- 🔒 **Privacy First** - No data storage, everything happens client-side
- ⚡ **Zero Backend** - Pure frontend solution, no servers needed


## 🚀 Live Demo

[View Live Demo](https://suppip-qr-generator.vercel.app)

## 🛠️ Tech Stack

- **HTML5** - Structure
- **Tailwind CSS** - Styling via CDN
- **Vanilla JavaScript** - Functionality
- **QRCode.js** - QR code generation library
- **Vercel** - Hosting

## 📦 Installation

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/qr-code-generator.git
   cd qr-code-generator
   ```

2. **Open in browser**
   ```bash   
   start index.html
   ```

That's it! No build process, no dependencies to install.


## 🌐 Deploy to Vercel

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/qr-code-generator)

### Other option: Manual Deploy

1. Fork this repository
2. Go to [Vercel](https://vercel.com)
3. Click "Add New" → "Project"
4. Import your GitHub repository
5. Click "Deploy"

## 📖 Usage

1. **Enter a URL** - Type any valid URL (must start with http:// or https://)
2. **Click Generate** - QR code appears instantly
3. **Download** - Click the download button to save as PNG
4. **Wait or Generate New** - QR code auto-deletes after 3 minutes

### Example URLs to Try

```
https://github.com
https://google.com
https://yourwebsite.com
```

## 🎯 How It Works

1. User enters a URL in the input field
2. JavaScript validates the URL format
3. QRCode.js library generates the QR code client-side
4. QR code is rendered on an HTML5 canvas
5. User can download the canvas as a PNG image
6. `setTimeout()` triggers after 3 minutes to clear the QR code
7. No data is ever sent to or stored on any server

## 🔧 Customization

### Change Auto-Expiry Time

Edit line 102 in `index.html`:

```javascript
let timeRemaining = 180; // Change to desired seconds
```

### Change QR Code Size

Edit lines 88-89 in `index.html`:

```javascript
width: 200,  // Change width
height: 200, // Change height
```

### Change Color Scheme

Modify the gradient in line 10:

```html
<body class="bg-gradient-to-br from-purple-500 via-pink-500 to-red-500">
```

## 📂 Project Structure

```
qr-code-generator/
│
├── index.html          # Main application file
├── README.md           # Project documentation
└── LICENSE             # MIT License (optional)
```

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 💡 Feature Ideas

Want to contribute? Here are some ideas:

- [ ] Custom QR code colors
- [ ] Multiple download formats (SVG, JPG)
- [ ] QR code size options
- [ ] Custom expiry time selector
- [ ] Dark mode toggle
- [ ] QR code history (session-based)
- [ ] Batch URL processing
- [ ] URL shortening integration
- [ ] QR code with logo/icon in center

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Afif Hakimi**
- GitHub: [@Afif-tech](https://github.com/Afif-tech)

## 🙏 Acknowledgments

- [QRCode.js](https://davidshimjs.github.io/qrcodejs/) - QR code generation library
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- [Vercel](https://vercel.com/) - Hosting platform

## 📊 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)

## 🐛 Known Issues

None currently. Found a bug? [Open an issue](https://github.com/yourusername/qr-code-generator/issues)!

## 📧 Contact

Have questions or suggestions? Feel free to [open an issue](https://github.com/yourusername/qr-code-generator/issues) or reach out!

---

⭐ If you found this project helpful, please give it a star!

Made with ❤️ by Pip
