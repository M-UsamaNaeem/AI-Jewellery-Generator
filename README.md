# LuxeGem AI - Premium Jewelry Design Platform

A modern, AI-powered jewelry design platform with a stunning glass-morphism UI. Create unique jewelry pieces using advanced AI models, featuring real-time generation, 3D visualization, and professional-grade export options.

## Project Overview

LuxeGem AI is a comprehensive web application that allows users to design jewelry through text descriptions. The platform features a modern dark theme with animated backgrounds, glass-morphism effects, and a premium gold and purple color scheme. It includes multiple user tiers (Free, Professional, Enterprise) with varying levels of features and capabilities.

## Features

### User Interface
- **Modern Glass-Morphism Design**: Beautiful frosted glass effects with animated gradient backgrounds
- **Responsive Layout**: Fully responsive design that works on all devices
- **Smooth Animations**: CSS animations and transitions throughout the interface
- **Premium Color Scheme**: Gold and purple gradients for a luxury feel
- **Custom Typography**: Playfair Display for headings, Inter for body text

### Core Functionality
- **AI-Powered Design Generation**: Create jewelry designs from text descriptions
- **Multiple Jewelry Types**: Necklaces, rings, earrings, bracelets, brooches, pendants
- **Style Selection**: Classic, modern, and vintage style options
- **Material Choices**: Gold, silver, platinum, rose gold
- **Real-time Preview**: See your designs as they are generated
- **Download Options**: Export designs in various formats

### User Tiers
- **Free Tier**: 5 designs per day, basic AI generation, standard resolution
- **Professional Tier**: Unlimited designs, advanced AI models, 4K exports, 3D visualization
- **Enterprise Tier**: Custom LoRA training, API access, white-label solution, dedicated support

### Pages
- **Home Page**: Landing page with hero section, features, gallery, and CTA
- **Design Selection**: Choose between free and corporate design paths
- **Free Design Studio**: Interactive design interface for free users
- **Login Page**: Secure login with demo credentials
- **Pricing Page**: Detailed pricing plans and comparison
- **FAQ Page**: Comprehensive frequently asked questions
- **About Us Page**: Company information and story

## Technology Stack

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Advanced styling with CSS variables, gradients, animations
- **Vanilla JavaScript**: No framework dependencies
- **Font Awesome**: Icon library
- **Google Fonts**: Playfair Display and Inter fonts

### Design Features
- **CSS Custom Properties**: For easy theming and maintenance
- **Backdrop Filter**: Glass-morphism effects
- **CSS Grid & Flexbox**: Modern layout systems
- **CSS Animations**: Smooth transitions and keyframe animations
- **Media Queries**: Responsive design breakpoints

## Project Structure

```
AI-Jewellery-Generator/
├── index.html              # Main landing page
├── design.html             # Design tier selection page
├── freedesign.html         # Free tier design studio
├── Login.html              # Login page
├── pricing.html            # Pricing plans page
├── faq.html                # FAQ page
├── AboutUs.html            # About us page
├── README.md               # Project documentation
├── .git/                   # Git repository
├── img-1.jpeg              # Gallery image 1
├── img-2.jpeg              # Gallery image 2
├── img-3.jpeg              # Gallery image 3
├── img-4.jpeg              # Gallery image 4
├── img-5.jpeg              # Gallery image 5
├── img-6.jpeg              # Gallery image 6
├── hero image.jpg          # Hero section image
├── free card.jpg           # Free tier card image
├── premium card.jpg        # Premium tier card image
├── text to jewellery.jpg   # Feature image
├── text to jewellery-2.jpg # Feature image
├── text to image 4.webp    # Feature image
└── [additional images]     # Other project assets
```

## Installation

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No server required - runs entirely in the browser
- No build process needed

### Setup Instructions

1. Clone the repository:
```bash
git clone https://github.com/Fraz133/AI-Jewellery-Generator.git
```

2. Navigate to the project directory:
```bash
cd AI-Jewellery-Generator
```

3. Open `index.html` in your web browser:
```bash
# On Windows
start index.html

# On macOS
open index.html

# On Linux
xdg-open index.html
```

Alternatively, use a local server for better development experience:
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (with http-server)
npx http-server
```

Then navigate to `http://localhost:8000` in your browser.

## Usage

### For Users

1. **Browse the Home Page**: Explore features, view the gallery, and learn about the platform
2. **Choose Your Plan**: Navigate to the design page to select between Free and Corporate tiers
3. **Start Designing**: 
   - For Free tier: Go to Free Design Studio
   - For Corporate tier: Login with your credentials
4. **Create Your Design**:
   - Describe your jewelry in the text area
   - Select jewelry type (necklace, ring, etc.)
   - Choose style (classic, modern, vintage)
   - Select material (gold, silver, etc.)
   - Click "Generate Design"
5. **Preview and Download**: View your generated design and download it

### Demo Credentials

For testing the login functionality, use these demo credentials:

- **Free Tier**: `freeuser` / `freepass`
- **Corporate Tier**: `corpuser_jewelry` / `corppassA`
- **Corporate Tier**: `corpuser_style` / `corppassB`
- **Corporate Tier**: `corpuser_mock` / `corppassC`

## Customization

### Changing Colors

Edit the CSS variables in the `:root` section of any HTML file:

```css
:root {
  --primary: #6b21a8;        /* Primary purple */
  --primary-light: #9333ea;  /* Light purple */
  --primary-dark: #4c1d95;   /* Dark purple */
  --gold: #d4af37;           /* Gold color */
  --gold-light: #f4d03f;     /* Light gold */
  --dark: #0f0f1a;           /* Dark background */
  --dark-light: #1a1a2e;     /* Light dark background */
  --glass: rgba(255, 255, 255, 0.1);     /* Glass effect */
  --glass-border: rgba(255, 255, 255, 0.2); /* Glass border */
}
```

### Modifying Content

All page content is in the HTML files. Simply edit the text, headings, or descriptions as needed.

### Adding New Pages

1. Create a new HTML file following the existing structure
2. Include the same CSS styles and navbar
3. Update the navigation links in all pages to include the new page

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Performance Considerations

- The application uses pure CSS animations for optimal performance
- No external JavaScript frameworks to load
- Images are optimized for web display
- CSS variables for efficient styling updates

## Future Enhancements

Potential improvements for the project:

- **Backend Integration**: Connect to actual AI generation APIs
- **User Authentication**: Implement real user registration and login
- **Database**: Store user designs and preferences
- **Payment Processing**: Integrate payment gateways for subscriptions
- **3D Model Viewer**: Implement Three.js for interactive 3D jewelry viewing
- **Mobile App**: Develop native mobile applications
- **API Documentation**: Create public API for developers
- **Collaboration Features**: Allow teams to work on designs together

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is for demonstration purposes. Please ensure you have appropriate rights to use any assets or code.

## Support

For questions or issues:
- Open an issue on GitHub
- Contact the development team
- Check the FAQ page on the website

## Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- The open-source community for inspiration and resources

## Version History

- **v2.0**: Complete UI overhaul with glass-morphism design, added pricing and FAQ pages, enhanced free design studio
- **v1.0**: Initial release with basic functionality

## Contact

For more information, visit the project repository or contact the development team.

---

**Note**: This is a frontend demonstration project. The AI generation functionality is simulated. For production use, integrate with actual AI/ML services for jewelry generation.