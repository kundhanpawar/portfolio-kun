# Kundhan Rao - Portfolio Website

A modern, responsive, and visually appealing personal portfolio website built with React and Tailwind CSS.

## 🎨 Features

- **Hero Section**: Eye-catching introduction with social media links
- **About Me**: Professional introduction with technical skills showcase
- **Projects**: Grid of project cards with technologies and links
- **Certifications**: Display of achievements and certifications
- **Contact**: Contact form and multiple ways to get in touch
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Dark Mode**: Beautiful dark theme throughout
- **Smooth Navigation**: Fixed navigation with smooth scrolling

## 📋 Project Structure

```
portfolio-kun/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Hero.jsx
│   │   ├── About.jsx
│   │   ├── Projects.jsx
│   │   ├── Certifications.jsx
│   │   └── Contact.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── package.json
├── tailwind.config.js
├── postcss.config.js
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. **Navigate to the project directory:**
```bash
cd portfolio-kun
```

2. **Install dependencies:**
```bash
npm install
```

Note: If you encounter issues with `react-icons`, you may need to install it separately:
```bash
npm install react-icons
```

### Development

3. **Start the development server:**
```bash
npm start
```

The portfolio website will open in your default browser at `http://localhost:3000`.

### Building for Production

4. **Build the optimized production bundle:**
```bash
npm run build
```

This creates a `build` directory with optimized files ready for deployment.

## 🛠️ Technologies Used

- **React 18**: Modern JavaScript library for building user interfaces
- **Tailwind CSS 3**: Utility-first CSS framework
- **React Icons**: Beautiful icon library for React
- **Vite** (optional): Fast build tool and dev server
- **PostCSS**: CSS processing tool for Tailwind

## 📱 Sections

### 1. **Hero Section** (`Hero.jsx`)
- Profile avatar placeholder
- Name and professional tagline
- Brief introduction
- Social media buttons (LinkedIn, GitHub, Email)
- Call-to-action buttons

### 2. **About Me** (`About.jsx`)
- Professional introduction
- Academic focus and interests
- Key highlights with icons
- Technical skills grid (C, C++, Python, etc.)

### 3. **Projects** (`Projects.jsx`)
- Project cards with descriptions
- Technologies used
- Key features
- Links to code and live demos
- Currently showcases:
  - Student Performance Analysis System
  - Automated Smart Lighting with Intensity Control

### 4. **Certifications** (`Certifications.jsx`)
- Certification cards with icons
- Issuer and date information
- Achievement summary
- Statistics dashboard

### 5. **Contact** (`Contact.jsx`)
- Contact information (email and phone)
- Contact form
- Social media links
- Footer with copyright

## 🎯 Customization

### Update Personal Information

Edit the following files to add your information:

- **Hero.jsx**: Update name, tagline, and social links
- **About.jsx**: Modify introduction and skills
- **Projects.jsx**: Add your projects with details
- **Certifications.jsx**: List your certifications
- **Contact.jsx**: Update contact information

### Styling

Modify `tailwind.config.js` to customize:
- Colors
- Typography
- Spacing
- Breakpoints

Edit `App.css` for custom animations and effects.

## 🔗 Social Links

Make sure to update these URLs in your components:
- LinkedIn: `https://linkedin.com/in/your-profile`
- GitHub: `https://github.com/your-username`
- Email: `your.email@example.com`

## 📦 Dependencies

Key packages included:
- `react`: ^18.2.0
- `react-dom`: ^18.2.0
- `tailwindcss`: ^3.3.0
- `react-icons`: ^4.x.x (if installed)

## 🚢 Deployment

You can deploy this portfolio to various platforms:

### Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm run build
# Then drag and drop the build folder to Netlify
```

### GitHub Pages
Update `package.json`:
```json
"homepage": "https://yourusername.github.io"
```

Then:
```bash
npm run build
npm install --save-dev gh-pages
```

## 📝 License

This project is open source and available under the MIT License.

## 💡 Tips for Enhancement

1. Add actual project images instead of emojis
2. Connect the contact form to a backend service (Formspree, Netlify Forms, etc.)
3. Add a blog section
4. Implement dark/light mode toggle
5. Add animations using Framer Motion
6. Integrate with GitHub API to show live projects
7. Add testimonials section

## 🤝 Support

For questions or issues, feel free to reach out:
- Email: pawarkundhan@gmail.com
- LinkedIn: [S Kundhan Rao Pawar](https://linkedin.com/in/s-kundhan-rao-pawar-619462384)
- GitHub: [kundhanpawar](https://github.com/kundhanpawar)

---

**Made with ❤️ by S Kundhan Rao Pawar**
