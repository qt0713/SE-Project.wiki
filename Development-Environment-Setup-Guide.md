### Prerequisites
- Node.js v18.x or higher
- MongoDB v5.0 or higher
- Git
- VS Code (recommended)

### Installation Steps

1. **Clone the repository**
```bash
git clone https://github.com/team-project/scooter-app.git
cd scooter-app
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
Create a `.env` file in the root directory with the following variables:
```
DB_CONNECTION_STRING=mongodb://localhost:27017/scooterdb
JWT_SECRET=your_jwt_secret_key
MAP_API_KEY=your_map_api_key
PORT=3000
```

4. **Initialize the database**
```bash
npm run init-db
```

5. **Start the development server**
```bash
npm run dev
```

### Running Tests
```bash
npm test
```

### Available Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Run production build
- `npm test` - Run test suite
- `npm run lint` - Check code style
- `npm run lint:fix` - Fix code style issues

```