# ShopEase - Mini E-commerce Storefront

A complete mini e-commerce storefront built with React.js, Tailwind CSS, and Context API for state management. Features product listing, search/filtering, shopping cart, and checkout functionality.

## 🚀 Features

- **Product Listing**: Browse products with search and category filtering
- **Product Details**: View detailed product information with image gallery
- **Shopping Cart**: Add, remove, and update quantities with persistent cart state
- **Checkout**: Complete form validation and simulated order processing
- **Responsive Design**: Optimized for mobile, tablet, and desktop
- **Modern UI**: Clean, professional design with smooth animations

## 🛠️ Tech Stack

- **Frontend**: React.js with Vite
- **Styling**: Tailwind CSS
- **State Management**: useContext and useReducer
- **Routing**: React Router DOM
- **API**: FakeStore API for product data
- **Icons**: Lucide React

## 📦 Installation & Setup

1. **Clone the repository**
   ```bash
   git clone [your-repo-url]
   cd shopease
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   ```
   http://localhost:5173
   ```

## 🏗️ Build for Production

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Preview production build**
   ```bash
   npm run preview
   ```

## 🚀 Deployment Options

### Vercel (Recommended)
1. Push your code to GitHub
2. Visit [vercel.com](https://vercel.com) and import your repository
3. Vercel will automatically detect it's a Vite project and deploy

### Netlify
1. Build your project: `npm run build`
2. Drag and drop the `dist` folder to [netlify.com](https://netlify.com)
3. Or connect your GitHub repository for automatic deployments

### Railway
1. Install Railway CLI: `npm install -g @railway/cli`
2. Login: `railway login`
3. Deploy: `railway up`

### Render
1. Connect your GitHub repository at [render.com](https://render.com)
2. Choose "Static Site" and set build command to `npm run build`
3. Set publish directory to `dist`

## 📁 Project Structure

```
src/
├── components/
│   ├── Header.jsx          # Navigation header with cart icon
│   ├── ProductList.jsx     # Product listing with search/filter
│   ├── ProductCard.jsx     # Individual product card
│   ├── ProductDetail.jsx   # Detailed product view
│   ├── Cart.jsx           # Shopping cart page
│   └── Checkout.jsx       # Checkout form and order processing
├── context/
│   └── CartContext.jsx    # Cart state management
├── utils/
│   └── api.js            # API helper functions
├── App.jsx               # Main app component with routing
├── main.jsx             # Application entry point
└── index.css           # Global styles and Tailwind imports
```

## 🔧 API Integration

The app uses the [FakeStore API](https://fakestoreapi.com/) for product data:
- Products: `https://fakestoreapi.com/products`
- Categories: `https://fakestoreapi.com/products/categories`
- Single Product: `https://fakestoreapi.com/products/{id}`

## 🎨 Design Features

- **Color Scheme**: Blue primary (#2563eb), Green secondary (#16a34a)
- **Typography**: Clean, readable fonts with proper hierarchy
- **Layout**: Grid-based responsive design
- **Animations**: Smooth transitions and hover effects
- **Icons**: Lucide React for consistent iconography

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px  
- **Desktop**: > 1024px

## 🛒 Cart Functionality

- Add products to cart
- Update quantities
- Remove items
- Persistent cart state across navigation
- Real-time total calculations
- Tax calculation (8%)

## ✅ Form Validation

The checkout form includes comprehensive validation for:
- Email format validation
- Required field validation
- Credit card number format (16 digits with spacing)
- Expiry date format (MM/YY)
- CVV validation (3 digits)

## 🎯 Future Enhancements

- User authentication
- Order history
- Product reviews and ratings
- Wishlist functionality
- Multiple payment options
- Real payment integration
- Inventory management

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

If you have any questions or issues, please open an issue on GitHub.

---

Built with ❤️ using React.js and Tailwind CSS