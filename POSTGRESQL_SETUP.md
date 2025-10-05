# PostgreSQL Setup Guide

This guide will help you set up PostgreSQL for the AgriVerse application, replacing the previous Supabase setup.

## Prerequisites

1. **PostgreSQL Installation**
   - Download and install PostgreSQL from [https://www.postgresql.org/download/](https://www.postgresql.org/download/)
   - Make sure to remember the password you set for the `postgres` user

2. **Node.js Dependencies**
   - The required PostgreSQL packages are already added to `package.json`
   - Run `npm install` to install the new dependencies

## Database Setup

### 1. Install PostgreSQL

**Windows:**
- Download the installer from the official PostgreSQL website
- Run the installer and follow the setup wizard
- Remember the password you set for the `postgres` user
- Make sure to add PostgreSQL to your PATH during installation

**macOS:**
```bash
# Using Homebrew
brew install postgresql
brew services start postgresql
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

### 2. Create Database and User

Connect to PostgreSQL as the superuser:

```bash
# Connect to PostgreSQL
psql -U postgres
```

Create the database and user:

```sql
-- Create database
CREATE DATABASE agriverse;

-- Create user (optional, you can use postgres user)
CREATE USER agriverse_user WITH PASSWORD 'your_secure_password';

-- Grant privileges
GRANT ALL PRIVILEGES ON DATABASE agriverse TO agriverse_user;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO agriverse_user;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO agriverse_user;

-- Exit psql
\q
```

### 3. Configure Environment Variables

Create a `.env` file in the `backend` directory:

```env
# PostgreSQL Database Configuration
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=agriverse
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_postgres_password

# Other existing environment variables...
OPENAI_API_KEY=your_openai_api_key_here
PORT=3001
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

### 4. Initialize Database Schema

Run the database setup script:

```bash
cd backend
npm run setup-db
```

This will:
- Create the necessary tables (`conversations`, `user_profiles`, `user_stats`)
- Set up indexes for better performance
- Verify the database connection

### 5. Start the Application

```bash
# Start the backend server
cd backend
npm run dev

# In another terminal, start the frontend
cd ../
npm run dev
```

## Database Schema

The application uses the following tables:

### conversations
- `id` (UUID, Primary Key)
- `user_id` (VARCHAR)
- `messages` (JSONB)
- `game_state` (JSONB)
- `nasa_data` (JSONB)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

### user_profiles
- `user_id` (VARCHAR, Primary Key)
- `name` (VARCHAR)
- `email` (VARCHAR)
- `region` (VARCHAR)
- `profile_data` (JSONB)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

### user_stats
- `user_id` (VARCHAR, Primary Key)
- `sustainability_score` (INTEGER)
- `total_harvests` (INTEGER)
- `water_saved` (DECIMAL)
- `co2_reduced` (DECIMAL)
- `biodiversity_score` (INTEGER)
- `achievements` (JSONB)
- `created_at` (TIMESTAMP)
- `updated_at` (TIMESTAMP)

## Troubleshooting

### Connection Issues

1. **PostgreSQL not running:**
   ```bash
   # Windows (if installed as service)
   net start postgresql
   
   # macOS
   brew services start postgresql
   
   # Linux
   sudo systemctl start postgresql
   ```

2. **Authentication failed:**
   - Check your username and password in the `.env` file
   - Make sure the user has proper permissions

3. **Database does not exist:**
   - Run the setup script: `npm run setup-db`
   - Or manually create the database in psql

### Performance Optimization

1. **Connection Pooling:** The application uses connection pooling for better performance
2. **Indexes:** Proper indexes are created for frequently queried columns
3. **JSONB:** Uses PostgreSQL's JSONB for efficient JSON storage and querying

## Migration from Supabase

The application has been updated to use PostgreSQL instead of Supabase:

- ✅ Removed `@supabase/supabase-js` dependency
- ✅ Added `pg` and `pg-pool` dependencies
- ✅ Created PostgreSQL service (`backend/services/postgres.js`)
- ✅ Updated database service to use PostgreSQL
- ✅ Created frontend PostgreSQL client (`src/lib/postgres.ts`)
- ✅ Added database setup script
- ✅ Updated environment variables

## Production Considerations

For production deployment:

1. **Use a managed PostgreSQL service** (AWS RDS, Google Cloud SQL, etc.)
2. **Set up proper backup strategies**
3. **Configure connection pooling limits**
4. **Use environment-specific database credentials**
5. **Enable SSL connections**
6. **Set up monitoring and logging**

## Support

If you encounter any issues:

1. Check the logs in `backend/logs/database.log`
2. Verify PostgreSQL is running: `pg_isready`
3. Test connection: `psql -U postgres -d agriverse`
4. Check environment variables are correctly set
