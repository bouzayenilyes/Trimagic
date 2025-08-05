# AI Image Studio

A modern web application for AI-powered image transformations using ImageKit.io. Transform your images with background removal, smart cropping, enhancement, and more - all powered by artificial intelligence.

![AI Image Studio](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat-square&logo=typescript)
![ImageKit](https://img.shields.io/badge/ImageKit.io-AI%20Powered-purple?style=flat-square)
![NextUI](https://img.shields.io/badge/NextUI-2.4-blue?style=flat-square)

## ✨ Features

### 🤖 AI-Powered Transformations
- **Background Removal** - Remove backgrounds instantly with AI
- **Smart Cropping** - Automatically crop to focus on important content
- **Face Detection** - Crop and focus on faces in portraits
- **Image Enhancement** - Improve quality with AI-powered enhancements
- **Drop Shadows** - Add realistic shadows to images

### 🎨 User Experience
- **Drag & Drop Upload** - Easy file uploading with visual feedback
- **Real-time Preview** - See transformations as you apply them
- **Demo Mode** - Try features without uploading your own images
- **Download Results** - Save transformed images instantly
- **Responsive Design** - Works perfectly on all devices

### 🔧 Technical Features
- **Secure Upload** - Server-side authentication for ImageKit
- **Progress Tracking** - Visual feedback during processing
- **Error Handling** - Graceful fallbacks and user feedback
- **Dark Mode** - Beautiful dark/light theme support

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm or yarn
- ImageKit.io account (free tier available)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai-image-studio
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up ImageKit.io**
   - Create a free account at [ImageKit.io](https://imagekit.io)
   - Get your API keys from the dashboard
   - Copy `.env.example` to `.env.local`

4. **Configure environment variables**
   ```bash
   # .env.local
   IMAGEKIT_PUBLIC_KEY=your_public_key_here
   IMAGEKIT_PRIVATE_KEY=your_private_key_here
   IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/your_id
   ```

5. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 🛠️ Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type-safe development
- **NextUI** - Modern React UI library
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Smooth animations
- **Lucide React** - Beautiful icons

### Backend & Services
- **ImageKit.io** - AI image transformation service
- **Next.js API Routes** - Serverless API endpoints
- **React Dropzone** - File upload handling

### Development Tools
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **TypeScript** - Static type checking

## 📁 Project Structure

```
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   │   └── upload-auth/   # ImageKit authentication
│   ├── layout.tsx         # Root layout
│   ├── page.tsx          # Main application
│   └── providers.tsx     # Theme and UI providers
├── components/            # Reusable components
│   ├── ui/               # UI primitives
│   └── ...               # Feature components
├── config/               # Configuration files
│   ├── imagekit.ts       # ImageKit setup & transformations
│   └── fonts.ts          # Font configuration
├── lib/                  # Utility functions
├── styles/               # Global styles
└── types/                # TypeScript type definitions
```

## 🎯 Available Transformations

| Transformation | Description | Cost (Credits) |
|---------------|-------------|----------------|
| Background Removal | AI-powered background removal | 10 |
| Premium BG Removal | Higher quality background removal | 130 |
| Smart Crop | Auto-crop to square format | Free |
| Face Crop | Crop focusing on faces | Free |
| Image Enhancement | Sharpen and improve contrast | Free |
| Drop Shadow | Add realistic shadows | 1 |
| Resize & Optimize | Optimize file size and dimensions | Free |

## 🔧 Configuration

### ImageKit Setup
The app uses ImageKit.io for AI transformations. Key configuration is in `config/imagekit.ts`:

```typescript
export const imagekitConfig = {
  urlEndpoint: "https://ik.imagekit.io/your_id",
  publicKey: "your_public_key",
};

export const transformationOptions = [
  {
    id: "bg-removal",
    name: "Background Removal",
    transformation: "e-bgremove",
    cost: 10,
  },
  // ... more transformations
];
```

### Environment Variables
Required environment variables:

```bash
IMAGEKIT_PUBLIC_KEY=        # Your ImageKit public key
IMAGEKIT_PRIVATE_KEY=       # Your ImageKit private key (server-side only)
IMAGEKIT_URL_ENDPOINT=      # Your ImageKit URL endpoint
```

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms
The app works on any platform that supports Next.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Development Guidelines
1. Follow the existing code style
2. Add TypeScript types for new features
3. Test your changes thoroughly
4. Update documentation as needed

### Adding New Transformations
To add new AI transformations:

1. Add the transformation to `config/imagekit.ts`
2. Update the UI in `app/page.tsx`
3. Test with demo images
4. Update this README

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [ImageKit.io](https://imagekit.io) for AI transformation services
- [NextUI](https://nextui.org) for the beautiful component library
- [Lucide](https://lucide.dev) for the icon set
- [Vercel](https://vercel.com) for hosting and deployment

## 📞 Support

If you have any questions or need help:

1. Check the [ImageKit.io documentation](https://docs.imagekit.io)
2. Open an issue in this repository
3. Contact the maintainers

---

**Built with ❤️ using Next.js and ImageKit.io**