# QuickCart

QuickCart is a modern full-stack e-commerce application built with Next.js 15 and React 19. It provides a storefront for browsing products, a shopping cart, address management, order flows, and a seller section, with Clerk authentication and MongoDB-backed user synchronization through Inngest.

## Features

- Responsive product storefront and product listings
- Featured products and promotional banners
- Shopping cart and order summary
- Add address and manage order details
- Customer order history and order-confirmation pages
- Seller-focused pages and navigation
- Clerk authentication and middleware protection
- MongoDB/Mongoose integration
- Automatic Clerk user create, update, and delete synchronization with Inngest

## Tech Stack

- [Next.js 15](https://nextjs.org/) with the App Router
- [React 19](https://react.dev/) and JavaScript
- [Tailwind CSS](https://tailwindcss.com/) and PostCSS
- [Clerk](https://clerk.com/) for authentication
- [MongoDB](https://www.mongodb.com/) and [Mongoose](https://mongoosejs.com/) for data storage
- [Inngest](https://www.inngest.com/) for event-driven background functions

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB database
- A Clerk application
- An optional local or hosted Inngest setup

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ami-404/QuickCart.git
   cd QuickCart
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create environment variables for the services used by the application. At minimum, configure:

   ```env
   MONGODB_URI=your_mongodb_connection_string
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   CLERK_SECRET_KEY=your_clerk_secret_key
   ```

   The application also connects to the MongoDB database named `quickcart`, appending that name to `MONGODB_URI` in `config/db.js`.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000).

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server with Turbopack |
| `npm run build` | Create a production build |
| `npm start` | Run the production build |
| `npm run lint` | Run ESLint |

## Project Structure

```text
app/        Next.js routes, pages, and API endpoints
assets/     Shared static project assets
components/ Reusable storefront and seller components
config/     Database and Inngest configuration
context/    Shared application state
lib/        Authentication and utility helpers
models/     Mongoose data models
public/     Public static files
```

## Authentication and Data Synchronization

Clerk middleware protects application routes. The Inngest functions in `config/inngest.js` listen for Clerk user lifecycle events and synchronize created, updated, and deleted users with MongoDB.

## Contributing

Contributions are welcome. To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Commit and push your changes.
4. Open a pull request describing your work.

## License

No license file is currently included. Please contact the repository owner before using or distributing this project.
