# Recipe App

Search for recipes by name, browse four cuisines, and open a dish to see its ingredients and cooking instructions. Built with React and the Spoonacular API.

![Recipe App homepage with cuisine filters, a search bar, and two rows of recipe cards](./recipe-app.jpg)

*The preview uses sample recipes and photos from [Unsplash](https://unsplash.com/). Live results vary.*

## Explore recipes

- Drag the **Our Vegetarian Picks** and **Popular Picks** carousels to browse dishes. The app caches both collections in local storage.
- Choose **Italian**, **American**, **Thai**, or **Japanese** to explore a cuisine.
- Type a dish name in the search bar and press Enter.
- Select a recipe and switch between **Ingredients** and **Instructions**.

## Run locally

Install Node.js and npm, then clone the repository and install the dependencies.

```bash
git clone https://github.com/Hyperion72R/Recipe-App.git
cd Recipe-App
npm ci
```

Get a [Spoonacular API key](https://spoonacular.com/food-api) and create a file named `.env.local` in the project root.

```dotenv
REACT_APP_API_KEY=your_spoonacular_api_key
```

Start the development server and open [localhost:3000](http://localhost:3000).

```bash
npm start
```

Restart the server after changing the key. Keep `.env.local` out of Git. The browser can read keys bundled by Create React App, so use a server-side proxy to protect your key in a public deployment.

## Built with

- React 17 and React Router 6 for the interface and navigation
- Styled Components and React Icons for styling and icons
- Splide for recipe carousels and Framer Motion for page transitions
- Spoonacular for recipe search and details
