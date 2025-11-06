# Product CRUD (Express + Mongoose)

## Description
Simple Node.js application demonstrating CRUD operations on a `Product` collection using Mongoose.

## Setup
1. Ensure MongoDB is running locally or provide a MongoDB connection string in the `MONGODB_URI` environment variable.
2. Install dependencies:
   ```
   npm install
   ```
3. Start the server:
   ```
   npm start
   ```
   Or during development:
   ```
   npm run dev
   ```

## API Endpoints
- `POST /products` - create a product. Body: `{ "name": "Phone", "price": 100, "category": "Electronics" }`
- `GET /products` - list all products
- `GET /products/:id` - get product by id
- `PUT /products/:id` - update product by id
- `DELETE /products/:id` - delete product by id

## Notes
- Uses basic validation in the Mongoose schema.
- Error handling returns JSON with `error` or `message` fields.
