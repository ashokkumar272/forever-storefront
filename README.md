# Forever Storefront

Full-stack commerce app with a React storefront, inventory and order administration, and Razorpay checkout.

[Open the storefront](https://forever-dl1q.onrender.com/)

![Storefront home](screenshots/home.png)

## From catalog to order

Filter the [collection](screenshots/collections.png), choose a size on the [product page](screenshots/product_details.png), then add the item to the cart. The Express API connects the React storefront and admin interface to MongoDB. Cloudinary handles product images. Use Razorpay test credentials for local checkout.

## Run locally

Install Node.js and npm, then run the following commands.

~~~sh
git clone https://github.com/ashokkumar272/forever-storefront.git
cd forever-storefront
npm install
npm install --prefix frontend
npm install --prefix admin
~~~

Create `backend/.env` with local settings. Replace the sample values before starting the API.

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=admin_password
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
PORT=4000
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

Start each process in its own terminal from the repository root.

| Component | Command |
| --- | --- |
| Express API | `npm start` |
| Customer storefront | `npm run dev --prefix frontend` |
| Admin dashboard | `npm run dev --prefix admin` |

Open the URLs printed by Vite. The API defaults to port 4000.
