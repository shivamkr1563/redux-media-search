# MediaSearch - React Redux Media Search App

A modern media search application built with React and Redux that allows users to search and save photos, videos, and GIFs from multiple sources.

## 🌟 Features

- **Multi-Source Search**: Search across photos (Unsplash), videos (Pexels), and GIFs (Tenor)
- **Tab Navigation**: Easy switching between different media types
- **Collection Management**: Save favorite media items to a personal collection
- **Local Storage**: Persists your collection across browser sessions
- **Toast Notifications**: Real-time feedback for add/remove actions
- **Responsive Design**: Modern UI with Tailwind CSS
- **Fast Performance**: Optimized with Redux Toolkit for state management

## 🛠️ Technologies Used

- **React 19** - UI library
- **Redux Toolkit** - State management
- **React Router DOM** - Client-side routing
- **Axios** - HTTP requests
- **Tailwind CSS** - Styling
- **React Toastify** - Toast notifications
- **Vite** - Build tool and dev server

## 📋 Prerequisites

Before running this project, make sure you have:

- Node.js (v14 or higher)
- npm or yarn
- API keys from:
  - [Unsplash API](https://unsplash.com/developers)
  - [Pexels API](https://www.pexels.com/api/)
  - [Tenor API](https://developers.google.com/tenor)

## 🚀 Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd redux-project
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory and add your API keys:
```env
VITE_UNSPLASH_KEY=your_unsplash_access_key
VITE_PEXELS_KEY=your_pexels_api_key
VITE_TENOR_KEY=your_tenor_api_key
```

4. Start the development server:
```bash
npm run dev
```

5. Open your browser and navigate to `http://localhost:5173`

## 📁 Project Structure

```
redux-project/
├── src/
│   ├── api/
│   │   └── mediaApi.js          # API integration
│   ├── components/
│   │   ├── Navbar.jsx           # Navigation bar
│   │   ├── SearchBar.jsx        # Search input component
│   │   ├── Tabs.jsx             # Media type tabs
│   │   ├── ResultGrid.jsx       # Search results display
│   │   ├── ResultCard.jsx       # Individual result card
│   │   └── CollectionCard.jsx   # Collection item card
│   ├── Pages/
│   │   ├── HomePage.jsx         # Search page
│   │   └── CollectionPage.jsx   # Saved collection page
│   ├── redux/
│   │   ├── store.js             # Redux store configuration
│   │   └── features/
│   │       ├── SearchSlice.js   # Search state management
│   │       └── collectionSlice.js # Collection state management
│   ├── App.jsx                  # Main app component
│   ├── main.jsx                 # Entry point
│   └── index.css                # Global styles
├── .env                         # Environment variables
├── package.json
└── README.md
```

## 🎯 Usage

### Searching for Media
1. Enter your search query in the search bar
2. Switch between Photos, Videos, and GIF tabs
3. Browse through the results
4. Click the "Save" button to add items to your collection

### Managing Your Collection
1. Click on "Collection" in the navigation bar
2. View all your saved media items
3. Click "Remove" to delete items from your collection
4. Use "Clear Collection" to remove all items at once

## 🔑 Key Features Explained

### Redux State Management
- **SearchSlice**: Manages search queries, active tab, results, loading, and error states
- **CollectionSlice**: Handles collection items with localStorage persistence

### API Integration
- **Unsplash**: High-quality stock photos
- **Pexels**: Free stock videos
- **Tenor**: Animated GIFs

## 🎨 Customization

The app uses CSS custom properties for theming. Update the colors in `src/index.css`:

```css
:root{
    --c1: rgb(7, 35, 67);      /* Dark blue */
    --c2: rgb(20, 65, 117);    /* Medium blue */
    --c3: rgb(29, 84, 108);    /* Teal */
    --c4: rgb(244, 244, 244);  /* Light gray */
}
```

## 📝 Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

Your Name - [GitHub Profile](https://github.com/YOUR-USERNAME)

## 🙏 Acknowledgments

- [Unsplash](https://unsplash.com) for the beautiful photos
- [Pexels](https://pexels.com) for the amazing videos
- [Tenor](https://tenor.com) for the entertaining GIFs

---

Made with ❤️ using React and Redux
