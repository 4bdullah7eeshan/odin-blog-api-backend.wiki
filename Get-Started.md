# Get Started

> The guide is for Linux machines.

## 1. Clone this repository

Based on how you have setup git on your local machine use any of the following methods.

### HTTPS

```bash
git clone https://github.com/4bdullah7eeshan/odin-blog-api-backend.git
cd odin-blog-api-backend
```

### SSH

```bash
git clone git@github.com:4bdullah7eeshan/odin-blog-api-backend.git
cd odin-blog-api-backend
```

### GitHub CLI

```bash
gh repo clone 4bdullah7eeshan/odin-blog-api-backend
cd odin-blog-api-backend
```

## 2. Install Dependencies

```
npm install
```

## 3. Create & Setup A PostgreSQL Database

We need two PostgreSQL databases, one for the main application and another for testing.

We can create and setup a PostgreSQL database either locally on our machine or on a cloud service provider.

### Local

If you already have PostgreSQL installed on your local machine, do the following:

1. Enter the PostgreSQL shell by tunning `psql` in your terminal.
2. Create a new database by running the following SQL command:

```sql
CREATE DATABASE <your_db_name>;
```

### Cloud

Here are a few free cloud database providers:

- [Neon](https://neon.tech/)
- [Supabase](https://supabase.com/)


Check their documentation for their guides.

## 4. Setup Environment Variables

### 4.1. Create a `.env` file

At the root of this project create a `.env` file

```bash
touch .env
```

### 4.2. Set the following

```
NODE_ENV="development"
PORT="3000"
DATABASE_URL="postgresql://<owner>:<password>@localhost:5432/<db_name>?schema=public"
TEST_DATABASE_URL="postgresql://<owner>:<password>@localhost:5432/<test_db_name>?schema=public"
JWT_SECRET="<>"
```

##### Learn more

- [Connect your database using JavaScript and PostgreSQL | Prisma Documentation](https://www.prisma.io/docs/getting-started/setup-prisma/start-from-scratch/relational-databases/connect-your-database-node-postgresql)

## 5. Run Migration

Run the following on your command line:

```bash
npx prisma migrate dev --name init
```

### Explanation

Inside the `prisma` directory at the root, there exists a `schema.prisma` file.

This file houses the data model design.

We need to map this data model to our actual PostgreSQL database that we setup so that the tables are created.

For this, we need to use the `prisma migrate` CLI command.

The above command does the following *two* things:

1. It creates a new SQL migration file for this migration
2. It runs the SQL migration file against the database


## 6. Start The Express Server

Run the following:

```bash
npm dev
```

### Explanation

I setup the following script in `package.json` file

```json
"scripts": {
    "dev": "NODE_ENV=development && node --watch main.js",
},
```

Running the above command will do the following *two* things:

1. Set up the environment as a development environment by setting the `NODE_ENV` environment variable to the value of `development`.
2. Runs `node --watch main.js`, which actually starts the Express server. The `--watch` flag auto-restarts the server upon any file changes.

#### Know more

- [--watch](https://nodejs.org/docs/latest-v20.x/api/cli.html#--watch)
