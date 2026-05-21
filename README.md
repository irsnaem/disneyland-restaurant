# disneyland-restaurant
disneyland-restaurant website 
{
  "name": "disneyland-restaurant",
  "private": true,
  "version": "0.0.1",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.43",
    "@types/react-dom": "^18.2.17",
    "@vitejs/plugin-react": "^4.2.1",
    "typescript": "^5.2.2",
    "vite": "^5.0.8",
    "tailwindcss": "^3.3.6",
    "postcss": "^8.4.31",
    "autoprefixer": "^10.4.16"
  }
}
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 3000,
    open: true
  }
})
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
{
  "compilerOptions": {
    "composite": true,
    "skipLibCheck": true,
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowSyntheticDefaultImports": true
  },
  "include": ["vite.config.ts"]
}
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        disney: {
          blue: '#113CCF',
          gold: '#FFB81C',
          red: '#ED1C24',
        }
      },
      fontFamily: {
        disney: ['Trebuchet MS', 'sans-serif'],
      }
    },
  },
  plugins: [],
}
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Disneyland Restaurant</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.tsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
@tailwind base;
@tailwind components;
@tailwind utilities;

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Trebuchet MS', sans-serif;
  color: #333;
}

html {
  scroll-behavior: smooth;
}
import React, { createContext, useState, ReactNode } from 'react';

type Language = 'en' | 'nl' | 'fr' | 'es';

interface LanguageContextType {
  language: Language;
  setLanguage: (lang: Language) => void;
}

export const LanguageContext = createContext<LanguageContextType | undefined>(undefined);

export const LanguageProvider: React.FC<{ children: ReactNode }> = ({ children }) => {
  const [language, setLanguage] = useState<Language>('en');

  return (
    <LanguageContext.Provider value={{ language, setLanguage }}>
      {children}
    </LanguageContext.Provider>
  );
};

export const useLanguage = (): LanguageContextType => {
  const context = React.useContext(LanguageContext);
  if (!context) {
    throw new Error('useLanguage must be used within LanguageProvider');
  }
  return context;
};

export const translations = {
  en: {
    nav: {
      home: 'Home',
      about: 'About',
      menu: 'Menu',
      experience: 'Experience',
      reviews: 'Reviews',
      booking: 'Book Now',
      contact: 'Contact'
    },
    hero: {
      title: 'Welcome to Disneyland Restaurant',
      subtitle: 'Experience the Magic of Disney Dining',
      cta: 'Book Your Table'
    },
    about: {
      title: 'About Us',
      description: 'Discover the enchanting world of Disneyland dining. Our restaurant brings the magic of Disney to every meal.'
    },
    menu: {
      title: 'Our Menu',
      appetizers: 'Appetizers',
      mains: 'Main Courses',
      desserts: 'Desserts',
      drinks: 'Beverages'
    },
    experience: {
      title: 'The Disney Experience',
      description: 'More than just food, it\'s an adventure'
    },
    reviews: {
      title: 'Guest Reviews',
      ratingGreat: 'Magical Experience!',
      ratingGood: 'Very Good'
    },
    booking: {
      title: 'Make a Reservation',
      name: 'Full Name',
      email: 'Email',
      date: 'Date',
      guests: 'Number of Guests',
      submit: 'Book Now'
    },
    footer: {
      copyright: '© 2024 Disneyland Restaurant. All rights reserved.',
      contact: 'Contact Us',
      address: 'Disneyland Park, Magic Kingdom'
    }
  },
  nl: {
    nav: {
      home: 'Start',
      about: 'Over Ons',
      menu: 'Menu',
      experience: 'Ervaring',
      reviews: 'Reviews',
      booking: 'Reserveren',
      contact: 'Contact'
    },
    hero: {
      title: 'Welkom bij Disneyland Restaurant',
      subtitle: 'Ervaar de Magie van Disney Dining',
      cta: 'Reserveer uw Tafel'
    },
    about: {
      title: 'Over Ons',
      description: 'Ontdek de betoverende wereld van Disneyland dining. Ons restaurant brengt de magie van Disney naar elke maaltijd.'
    },
    menu: {
      title: 'Ons Menu',
      appetizers: 'Voorgerechten',
      mains: 'Hoofdgerechten',
      desserts: 'Nagerechten',
      drinks: 'Dranken'
    },
    experience: {
      title: 'De Disney Ervaring',
      description: 'Meer dan alleen eten, het is een avontuur'
    },
    reviews: {
      title: 'Gastenreviews',
      ratingGreat: 'Magisch Ervaring!',
      ratingGood: 'Erg Goed'
    },
    booking: {
      title: 'Maak een Reservering',
      name: 'Volledige Naam',
      email: 'E-mail',
      date: 'Datum',
      guests: 'Aantal Gasten',
      submit: 'Reserveren'
    },
    footer: {
      copyright: '© 2024 Disneyland Restaurant. Alle rechten voorbehouden.',
      contact: 'Neem Contact Op',
      address: 'Disneyland Park, Magic Kingdom'
    }
  },
  fr: {
    nav: {
      home: 'Accueil',
      about: 'À Propos',
      menu: 'Menu',
      experience: 'Expérience',
      reviews: 'Avis',
      booking: 'Réserver',
      contact: 'Contact'
    },
    hero: {
      title: 'Bienvenue au Restaurant Disneyland',
      subtitle: 'Vivez la Magie de la Gastronomie Disney',
      cta: 'Réservez Votre Table'
    },
    about: {
      title: 'À Propos de Nous',
      description: 'Découvrez le monde enchanteur de la gastronomie Disneyland. Notre restaurant apporte la magie de Disney à chaque repas.'
    },
    menu: {
      title: 'Notre Menu',
      appetizers: 'Entrées',
      mains: 'Plats Principaux',
      desserts: 'Desserts',
      drinks: 'Boissons'
    },
    experience: {
      title: 'L\'Expérience Disney',
      description: 'Plus que de la nourriture, c\'est une aventure'
    },
    reviews: {
      title: 'Avis des Clients',
      ratingGreat: 'Expérience Magique!',
      ratingGood: 'Très Bien'
    },
    booking: {
      title: 'Faire une Réservation',
      name: 'Nom Complet',
      email: 'E-mail',
      date: 'Date',
      guests: 'Nombre de Convives',
      submit: 'Réserver'
    },
    footer: {
      copyright: '© 2024 Restaurant Disneyland. Tous droits réservés.',
      contact: 'Contactez-Nous',
      address: 'Parc Disneyland, Magic Kingdom'
    }
  },
  es: {
    nav: {
      home: 'Inicio',
      about: 'Acerca de',
      menu: 'Menú',
      experience: 'Experiencia',
      reviews: 'Reseñas',
      booking: 'Reservar',
      contact: 'Contacto'
    },
    hero: {
      title: 'Bienvenido al Restaurante Disneyland',
      subtitle: 'Experimenta la Magia de la Gastronomía Disney',
      cta: 'Reserva tu Mesa'
    },
    about: {
      title: 'Acerca de Nosotros',
      description: 'Descubre el mundo encantador de la gastronomía de Disneyland. Nuestro restaurante lleva la magia de Disney a cada comida.'
    },
    menu: {
      title: 'Nuestro Menú',
      appetizers: 'Aperitivos',
      mains: 'Platos Principales',
      desserts: 'Postres',
      drinks: 'Bebidas'
    },
    experience: {
      title: 'La Experiencia Disney',
      description: 'Más que comida, es una aventura'
    },
    reviews: {
      title: 'Opiniones de Clientes',
      ratingGreat: '¡Experiencia Mágica!',
      ratingGood: 'Muy Bueno'
    },
    booking: {
      title: 'Hacer una Reserva',
      name: 'Nombre Completo',
      email: 'Correo Electrónico',
      date: 'Fecha',
      guests: 'Número de Comensales',
      submit: 'Reservar'
    },
    footer: {
      copyright: '© 2024 Restaurante Disneyland. Todos los derechos reservados.',
      contact: 'Contáctenos',
      address: 'Parque Disneyland, Magic Kingdom'
    }
  }
};
import React from 'react';
import { useLanguage, translations } from '../context/LanguageContext';

export const Navbar: React.FC = () => {
  const { language, setLanguage } = useLanguage();
  const t = translations[language];

  return (
    <nav className="bg-disney-blue text-white shadow-lg sticky top-0 z-50">
      <div className="max-w-6xl mx-auto px-4 py-4 flex justify-between items-center">
        <div className="text-2xl font-bold text-disney-gold">🏰 Disney Restaurant</div>
        
        <ul className="hidden md:flex gap-8 items-center">
          <li><a href="#home" className="hover:text-disney-gold transition">{t.nav.home}</a></li>
          <li><a href="#about" className="hover:text-disney-gold transition">{t.nav.about}</a></li>
          <li><a href="#menu" className="hover:text-disney-gold transition">{t.nav.menu}</a></li>
          <li><a href="#experience" className="hover:text-disney-gold transition">{t.nav.experience}</a></li>
          <li><a href="#reviews" className="hover:text-disney-gold transition">{t.nav.reviews}</a></li>
          <li><a href="#booking" className="hover:text-disney-gold transition">{t.nav.booking}</a></li>
        </ul>

        <div className="flex gap-2">
          <button onClick={() => setLanguage('en')} className={`px-2 py-1 rounded ${language === 'en' ? 'bg-disney-gold text-disney-blue' : 'hover:bg-disney-gold hover:text-disney-blue'} transition`}>EN</button>
          <button onClick={() => setLanguage('nl')} className={`px-2 py-1 rounded ${language === 'nl' ? 'bg-disney-gold text-disney-blue' : 'hover:bg-disney-gold hover:text-disney-blue'} transition`}>NL</button>
          <button onClick={() => setLanguage('fr')} className={`px-2 py-1 rounded ${language === 'fr' ? 'bg-disney-gold text-disney-blue' : 'hover:bg-disney-gold hover:text-disney-blue'} transition`}>FR</button>
          <button onClick={() => setLanguage('es')} className={`px-2 py-1 rounded ${language === 'es' ? 'bg-disney-gold text-disney-blue' : 'hover:bg-disney-gold hover:text-disney-blue'} transition`}>ES</button>
        </div>
      </div>
    </nav>
  );
};
import React from 'react';
import { useLanguage, translations } from '../context/LanguageContext';

export const Hero: React.FC = () => {
  const { language } = useLanguage();
  const t = translations[language];

  return (
    <div id="home" className="relative bg-gradient-to-r from-disney-blue to-disney-red text-white py-32 text-center">
      <div className="max-w-4xl mx-auto px-4">
        <h1 className="text-5xl font-bold mb-4 animate-pulse">{t.hero.title}</h1>
        <p className="text-2xl mb-8 text-disney-gold">{t.hero.subtitle}</p>
        <button className="bg-disney-gold text-disney-blue px-8 py-4 rounded-full text-xl font-bold hover:bg-white transition transform hover:scale-105">
          ✨ {t.hero.cta}
        </button>
      </div>
    </div>
  );
};
import React from 'react';
import { useLanguage, translations } from '../context/LanguageContext';

export const About: React.FC = () => {
  const { language } = useLanguage();
  const t = translations[language];

  return (
    <div id="about" className="py-16 bg-gray-50">
      <div className="max-w-4xl mx-auto px-4">
        <h2 className="text-4xl font-bold text-center text-disney-blue mb-8">{t.about.title}</h2>
        <p className="text-lg text-gray-700 text-center mb-8">{t.about.description}</p>
        
        <div className="grid md:grid-cols-3 gap-8 mt-12">
          <div className="bg-white p-6 rounded-lg shadow-lg text-center hover:shadow-xl transition">
            <div className="text-4xl mb-4">🍽️</div>
            <h3 className="text-xl font-bold text-disney-blue mb-2">Quality Cuisine</h3>
            <p>Authentic Disney recipes with premium ingredients</p>
          </div>
          <div className="bg-white p-6 rounded-lg shadow-lg text-center hover:shadow-xl transition">
            <div className="text-4xl mb-4">🎭</div>
            <h3 className="text-xl font-bold text-disney-blue mb-2">Entertainment</h3>
            <p>Live performances and interactive experiences</p>
          </div>
          <div className="bg-white p-6 rounded-lg shadow-lg text-center hover:shadow-xl transition">
            <div className="text-4xl mb-4">✨</div>
            <h3 className="text-xl font-bold text-disney-blue mb-2">Magic Atmosphere</h3>
            <p>Immersive theming and Disney magic everywhere</p>
          </div>
        </div>
      </div>
    </div>
  );
};
import React from 'react';
import { useLanguage, translations } from '../context/LanguageContext';

export const Menu: React.FC = () => {
  const { language } = useLanguage();
  const t = translations[language];

  const menuItems = [
    { name: 'Mickey Burger', price: '$15.99', category: 'mains', emoji: '🍔' },
    { name: 'Cinderella Pasta', price: '$18.99', category: 'mains', emoji: '🍝' },
    { name: 'Princess Salad', price: '$12.99', category: 'appetizers', emoji: '🥗' },
    { name: 'Magic Soup', price: '$8.99', category: 'appetizers', emoji: '🍲' },
    { name: 'Castle Cake', price: '$8.99', category: 'desserts', emoji: '🎂' },
    { name: 'Enchanted Tiramisu', price: '$9.99', category: 'desserts', emoji: '✨' },
    { name: 'Magical Smoothie', price: '$7.99', category: 'drinks', emoji: '🧃' },
    { name: 'Disney Lemonade', price: '$5.99', category: 'drinks', emoji: '🍋' },
  ];

  return (
    <div id="menu" className="py-16 bg-white">
      <div className="max-w-6xl mx-auto px-4">
        <h2 className="text-4xl font-bold text-center text-disney-blue mb-12">{t.menu.title}</h2>
        
        <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
          {menuItems.map((item, idx) => (
            <div key={idx} className="bg-gradient-to-br from-disney-blue to-blue-700 text-white p-6 rounded-lg shadow-lg hover:shadow-xl transition transform hover:scale-105">
              <div className="text-4xl mb-2">{item.emoji}</div>
              <h3 className="text-lg font-bold mb-2">{item.name}</h3>
              <p className="text-disney-gold text-xl font-bold">{item.price}</p>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
};
import React from 'react';
import { useLanguage, translations } from '../context/LanguageContext';

export const Experience: React.FC = () => {
  const { language } = useLanguage();
  const t = translations[language];

  return (
    <div id="experience" className="py-16 bg-gradient-to-r from-disney-red to-disney-blue text-white">
      <div className="max-w-4xl mx-auto px-4">
        <h2 className="text-4xl font-bold text-center mb-8">{t.experience.title}</h2>
        <p className="text-xl text-center mb-12">{t.experience.description}</p>
        
        <div className="grid md:grid-cols-2 gap-8">
          <div className="bg-white bg-opacity-20 backdrop-blur p-8 rounded-lg">
            <h3 className="text-2xl font-bold mb-4">🎪 Live Entertainment</h3>
            <p>Enjoy performances by Disney character look-alikes during your meal</p>
          </div>
          <div className="bg-white bg-opacity-20 backdrop-blur p-8 rounded-lg">
            <h3 className="text-2xl font-bold mb-4">🎨 Interactive Dining</h3>
            <p>Participate in magic shows and Disney trivia games</p>
          </div>
          <div className="bg-white bg-opacity-20 backdrop-blur p-8 rounded-lg">
            <h3 className="text-2xl font-bold mb-4">📸 Photo Moments</h3>
            <p>Create magical memories with themed photo backdrops</p>
          </div>
          <div className="bg-white bg-opacity-20 backdrop-blur p-8 rounded-lg">
            <h3 className="text-2xl font-bold mb-4">🎁 Souvenir Gifts</h3>
            <p>Take home exclusive Disney restaurant merchandise</p>
          </div>
        </div>
      </div>
    </div>
  );
};
import React from 'react';
import { useLanguage, translations } from '../context/LanguageContext';

export const Reviews: React.FC = () => {
  const { language } = useLanguage();
  const t = translations[language];

  const reviews = [
    { name: 'Sarah M.', rating: 5, comment: 'Absolutely magical! The food was delicious and the atmosphere was perfect.' },
    { name: 'John D.', rating: 5, comment: 'Best Disney dining experience ever. Worth every penny!' },
    { name: 'Emma K.', rating: 4, comment: 'Great service and amazing food. The entertainment was fantastic!' },
    { name: 'Lisa P.', rating: 5, comment: 'My kids loved it! The character interactions made it unforgettable.' },
  ];

  return (
    <div id="reviews" className="py-16 bg-gray-50">
      <div className="max-w-4xl mx-auto px-4">
        <h2 className="text-4xl font-bold text-center text-disney-blue mb-12">{t.reviews.title}</h2>
        
        <div className="grid md:grid-cols-2 gap-8">
          {reviews.map((review, idx) => (
            <div key={idx} className="bg-white p-6 rounded-lg shadow-lg hover:shadow-xl transition">
              <div className="flex justify-between items-start mb-4">
                <h3 className="font-bold text-lg text-disney-blue">{review.name}</h3>
                <div className="text-disney-gold">{'⭐'.repeat(review.rating)}</div>
              </div>
              <p className="text-gray-700">{review.comment}</p>
            </div>
          ))}
        </div>
      </div>
    </div>
  );
};
import React, { useState } from 'react';
import { useLanguage, translations } from '../context/LanguageContext';

export const Booking: React.FC = () => {
  const { language } = useLanguage();
  const t = translations[language];
  
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    date: '',
    guests: '2',
  });

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    alert(`Booking confirmed for ${formData.name}! Check your email for confirmation.`);
    setFormData({ name: '', email: '', date: '', guests: '2' });
  };

  const handleChange = (e: React.ChangeEvent<HTMLInputElement | HTMLSelectElement>) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.value,
    });
  };

  return (
    <div id="booking" className="py-16 bg-gradient-to-r from-disney-gold to-yellow-400">
      <div className="max-w-2xl mx-auto px-4">
        <h2 className="text-4xl font-bold text-center text-disney-blue mb-12">{t.booking.title}</h2>
        
        <form onSubmit={handleSubmit} className="bg-white p-8 rounded-lg shadow-lg">
          <div className="mb-6">
            <label className="block text-gray-700 font-bold mb-2">{t.booking.name}</label>
            <input 
              type="text" 
              name="name"
              value={formData.name}
              onChange={handleChange}
              required
              className="w-full px-4 py-2 border-2 border-disney-blue rounded focus:outline-none focus:border-disney-gold"
            />
          </div>

          <div className="mb-6">
            <label className="block text-gray-700 font-bold mb-2">{t.booking.email}</label>
            <input 
              type="email" 
              name="email"
              value={formData.email}
              onChange={handleChange}
              required
              className="w-full px-4 py-2 border-2 border-disney-blue rounded focus:outline-none focus:border-disney-gold"
            />
          </div>

          <div className="mb-6">
            <label className="block text-gray-700 font-bold mb-2">{t.booking.date}</label>
            <input 
              type="date" 
              name="date"
              value={formData.date}
              onChange={handleChange}
              required
              className="w-full px-4 py-2 border-2 border-disney-blue rounded focus:outline-none focus:border-disney-gold"
            />
          </div>

          <div className="mb-8">
            <label className="block text-gray-700 font-bold mb-2">{t.booking.guests}</label>
            <select 
              name="guests"
              value={formData.guests}
              onChange={handleChange}
              className="w-full px-4 py-2 border-2 border-disney-blue rounded focus:outline-none focus:border-disney-gold"
            >
              <option value="1">1</option>
              <option value="2">2</option>
              <option value="3">3</option>
              <option value="4">4</option>
              <option value="5">5</option>
              <option value="6">6+</option>
            </select>
          </div>

          <button 
            type="submit"
            className="w-full bg-disney-blue text-white py-3 rounded-lg font-bold text-lg hover:bg-blue-800 transition transform hover:scale-105"
          >
            ✨ {t.booking.submit}
          </button>
        </form>
      </div>
    </div>
  );
};
import React from 'react';
import { useLanguage, translations } from '../context/LanguageContext';

export const Footer: React.FC = () => {
  const { language } = useLanguage();
  const t = translations[language];

  return (
    <footer className="bg-disney-blue text-white py-12">
      <div className="max-w-6xl mx-auto px-4">
        <div className="grid md:grid-cols-3 gap-8 mb-8">
          <div>
            <h3 className="text-2xl font-bold text-disney-gold mb-4">🏰 Disney Restaurant</h3>
            <p>Where magic meets cuisine</p>
          </div>
          <div>
            <h3 className="text-xl font-bold mb-4">{t.footer.contact}</h3>
            <p>📞 +1-555-DISNEY</p>
            <p>📧 info@disneyrestaurant.com</p>
          </div>
          <div>
            <h3 className="text-xl font-bold mb-4">{t.footer.address}</h3>
            <p>🏰 Magic Kingdom Park</p>
            <p>Walt Disney World Resort</p>
          </div>
        </div>
        
        <div className="border-t border-disney-gold pt-8 text-center">
          <p className="text-disney-gold">{t.footer.copyright}</p>
          <div className="mt-4 flex justify-center gap-4">
            <a href="#" className="hover:text-disney-gold transition">Facebook</a>
            <a href="#" className="hover:text-disney-gold transition">Instagram</a>
            <a href="#" className="hover:text-disney-gold transition">Twitter</a>
          </div>
        </div>
      </div>
    </footer>
  );
};
import React from 'react';
import { LanguageProvider } from './context/LanguageContext';
import { Navbar } from './components/Navbar';
import { Hero } from './components/Hero';
import { About } from './components/About';
import { Menu } from './components/Menu';
import { Experience } from './components/Experience';
import { Reviews } from './components/Reviews';
import { Booking } from './components/Booking';
import { Footer } from './components/Footer';

function App() {
  return (
    <LanguageProvider>
      <div className="min-h-screen bg-gray-100">
        <Navbar />
        <Hero />
        <About />
        <Menu />
        <Experience />
        <Reviews />
        <Booking />
        <Footer />
      </div>
    </LanguageProvider>
  );
}

export default App;
# Logs
logs
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*
lerna-debug.log*

node_modules
dist
dist-ssr
*.local

# Editor directories and files
.vscode/*
!.vscode/extensions.json
.idea
.DS_Store
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw?
# 🏰 Disneyland Restaurant Website

A magical, fully responsive restaurant website built with React, TypeScript, Tailwind CSS, and Vite.

## ✨ Features

- **Multi-language Support**: English, Dutch, French, and Spanish
- **Responsive Design**: Works perfectly on all devices
- **Interactive Components**: Menu, Reviews, Booking System
- **Modern Tech Stack**: React 18, TypeScript, Tailwind CSS, Vite
- **Disney Themed**: Beautiful gradient colors and animations
- **Smooth Scrolling**: Navigation sections with smooth scroll behavior

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/irsnaem/disneyland-restaurant.git
cd disneyland-restaurantnpm installnpm run devnpm run build src/
├── components/          # React components
│   ├── Navbar.tsx
│   ├── Hero.tsx
│   ├── About.tsx
│   ├── Menu.tsx
│   ├── Experience.tsx
│   ├── Reviews.tsx
│   ├── Booking.tsx
│   └── Footer.tsx
├── context/             # React context (Language)
│   └── LanguageContext.tsx
├── App.tsx             # Main App component
├── main.tsx            # React entry point
└── index.css           # Global styles

public/                 # Static assets
package.json            # Dependencies
vite.config.ts          # Vite configuration
tailwind.config.js      # Tailwind CSS configuration colors: {
  disney: {
    blue: '#113CCF',
    gold: '#FFB81C',
    red: '#ED1C24',
  }
} src/context/LanguageContext.tsx src/context/LanguageContext.tsx 
