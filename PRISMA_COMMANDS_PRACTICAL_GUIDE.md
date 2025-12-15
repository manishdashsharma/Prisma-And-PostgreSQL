# Prisma Commands: Practical Step-by-Step Guide

> **Real workflow ke saath seekho - Kab, Kaha, Kaise use karte hain har command**

---

## 📋 Table of Contents

1. [Project Setup - Starting from Scratch](#1-project-setup)
2. [Daily Development Workflow](#2-daily-development)
3. [Database Changes - Schema Updates](#3-schema-updates)
4. [Viewing Data](#4-viewing-data)
5. [Production Deployment](#5-production)
6. [Troubleshooting Commands](#6-troubleshooting)
7. [Real Project Example](#7-real-example)

---

## 1. Project Setup - Starting from Scratch

### Scenario: Naya project shuru kar rahe ho

#### Step 1: Initialize Prisma

**Kab**: Project mein pehli baar Prisma add kar rahe ho
**Kaha**: Terminal mein, project root directory mein

```bash
# Terminal mein type karo
cd /Users/manish/Developer/Sandbox/my-new-project
npx prisma init
```

**Output**:
```
✔ Your Prisma schema was created at prisma/schema.prisma
  You can now open it in your favorite editor.

✔ .env file was created
  Next steps:
  1. Set the DATABASE_URL in the .env file
  2. Run prisma db push to create your database tables
```

**Kya files create hui**:
```
my-new-project/
├── prisma/
│   └── schema.prisma    ← New! Database schema yaha
├── .env                 ← New! Database URL yaha
├── package.json
└── node_modules/
```

#### Step 2: Configure Database URL

**Kaha**: `.env` file mein
**Kya karna hai**: Database connection string add karo

```bash
# .env file open karo
nano .env

# Ya VS Code mein
code .env
```

**Content**:
```env
# Before (default)
DATABASE_URL="postgresql://johndoe:randompassword@localhost:5432/mydb"

# After (your actual database)
DATABASE_URL="postgresql://postgres:postgres123@localhost:5432/mydb"
```

#### Step 3: Create Your First Model

**Kaha**: `prisma/schema.prisma` file mein
**Kya karna hai**: Apna pehla table define karo

```bash
# Schema file open karo
code prisma/schema.prisma
```

**Edit karo**:
```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ← Yaha apna model add karo
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

#### Step 4: Create Database & Tables

**Kab**: Pehli baar database tables create kar rahe ho
**Kaha**: Terminal mein

**Option 1: With Migration (Recommended for production)**
```bash
npx prisma migrate dev --name init
```

**Output**:
```
Applying migration `20241215100000_init`

The following migration(s) have been created and applied from new schema changes:

migrations/
  └─ 20241215100000_init/
    └─ migration.sql

✔ Generated Prisma Client
```

**Option 2: Quick Push (Only for prototyping)**
```bash
npx prisma db push
```

#### Step 5: Generate Prisma Client

**Kab**: Schema changes ke baad (automatic in migrate dev)
**Kaha**: Terminal mein

```bash
npx prisma generate
```

**Output**:
```
✔ Generated Prisma Client to ./node_modules/@prisma/client
```

**Ab tum code mein use kar sakte ho**:
```javascript
// app.js
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

// Use it!
const users = await prisma.user.findMany()
```

---

## 2. Daily Development Workflow

### Scenario: Roz development kar rahe ho

#### Morning: Start Development

**Step 1: Pull latest code**
```bash
git pull origin main
```

**Step 2: Install dependencies (if package.json changed)**
```bash
npm install
```

**Step 3: Apply pending migrations**
```bash
npx prisma migrate dev
```

**Kya hota hai**:
- Automatically detects new migration files from git
- Applies them to your local database
- Generates latest Prisma Client

#### During Development: Testing Queries

**Want to quickly test a query?**

**Option 1: Prisma Studio (Visual GUI)**
```bash
npx prisma studio
```

**Opens**: `http://localhost:5555`

**Kya kar sakte ho**:
- ✅ View all tables
- ✅ Add/Edit/Delete records
- ✅ Filter and search
- ✅ No SQL needed!

```
┌─────────────────────────────────────┐
│  Prisma Studio (Browser)            │
├─────────────────────────────────────┤
│  Tables:                            │
│  ► User (10 records)                │
│  ► Post (50 records)                │
│  ► Comment (200 records)            │
│                                     │
│  [+ Add Record] [🔍 Search]         │
└─────────────────────────────────────┘
```

**Option 2: Write a test script**
```bash
# Create test file
touch test-query.js
```

```javascript
// test-query.js
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()

async function test() {
  const users = await prisma.user.findMany({
    take: 5
  })
  console.log(users)
}

test()
```

```bash
# Run it
node test-query.js
```

---

## 3. Schema Updates - Adding/Changing Tables

### Scenario 1: Add New Table

**Example**: Posts table add karna hai

#### Step 1: Update Schema

**Kaha**: `prisma/schema.prisma`

```prisma
model User {
  id    String @id @default(cuid())
  email String @unique
  name  String
  posts Post[]  // ← New relation
}

// ← New model
model Post {
  id        String   @id @default(cuid())
  title     String
  content   String
  published Boolean  @default(false)
  authorId  String
  author    User     @relation(fields: [authorId], references: [id])
  createdAt DateTime @default(now())
}
```

#### Step 2: Create Migration

**Kaha**: Terminal

```bash
npx prisma migrate dev --name add_posts
```

**Kya hota hai**:
```
Prisma Migrate created the following migration:

migrations/
  └─ 20241215110000_add_posts/
    └─ migration.sql   ← SQL commands yaha

✔ Generated Prisma Client (2s)
```

**Migration file check karo**:
```bash
cat prisma/migrations/20241215110000_add_posts/migration.sql
```

```sql
-- CreateTable
CREATE TABLE "Post" (
    "id" TEXT NOT NULL,
    "title" TEXT NOT NULL,
    "content" TEXT NOT NULL,
    "published" BOOLEAN NOT NULL DEFAULT false,
    "authorId" TEXT NOT NULL,
    "createdAt" TIMESTAMP(3) NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT "Post_pkey" PRIMARY KEY ("id")
);

-- CreateIndex
CREATE INDEX "Post_authorId_idx" ON "Post"("authorId");

-- AddForeignKey
ALTER TABLE "Post" ADD CONSTRAINT "Post_authorId_fkey"
  FOREIGN KEY ("authorId") REFERENCES "User"("id")
  ON DELETE RESTRICT ON UPDATE CASCADE;
```

#### Step 3: Use in Code

```javascript
// Now you can use it!
const post = await prisma.post.create({
  data: {
    title: 'My First Post',
    content: 'Hello World!',
    author: {
      connect: { id: 'user-123' }
    }
  }
})
```

---

### Scenario 2: Modify Existing Table

**Example**: User table mein `age` field add karna hai

#### Step 1: Update Schema

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String
  age       Int?     // ← New field (optional)
  posts     Post[]
  createdAt DateTime @default(now())
}
```

#### Step 2: Create Migration

```bash
npx prisma migrate dev --name add_user_age
```

**Prisma puchega** (if data exists):
```
⚠ We need to reset the PostgreSQL database "mydb"
  Do you want to continue? › (y/N)
```

**Options**:
- `y` = Reset database (⚠️ **All data lost!**)
- `N` = Cancel and fix manually

**Better approach** (if data important hai):
```bash
# Cancel the migration
# Edit migration file manually to set default
```

---

### Scenario 3: Delete a Field

**Example**: User se `age` field remove karna hai

#### Step 1: Remove from Schema

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String
  // age    Int?     ← Removed
  posts     Post[]
}
```

#### Step 2: Create Migration

```bash
npx prisma migrate dev --name remove_user_age
```

**Warning aayegi**:
```
⚠ You are about to drop the column `age` on the `User` table.
  All data in the column will be lost.
```

---

## 4. Viewing Data

### Command: `npx prisma studio`

**Kab use karein**:
- ✅ Database ka data dekhna ho
- ✅ Quick testing/debugging
- ✅ Manual data entry karna ho
- ✅ Relations verify karna ho

**Kaha run karein**: Terminal (project root)

```bash
npx prisma studio
```

**Output**:
```
Prisma Studio is up on http://localhost:5555
```

**Browser mein**:
```
http://localhost:5555
```

**Features**:
1. **View Records**
   - Click on any table
   - See all data in grid format

2. **Filter**
   ```
   email contains "gmail"
   age > 18
   ```

3. **Add Record**
   - Click "Add Record" button
   - Fill form
   - Save

4. **Edit Record**
   - Click on any cell
   - Edit inline
   - Auto-saves

5. **Delete Record**
   - Select row
   - Click delete icon

6. **View Relations**
   - Click on relation field
   - See connected records

---

## 5. Production Deployment

### Step-by-Step Production Deploy

#### Before Deploying

**Kaha**: Local machine pe

**Step 1: Commit migrations**
```bash
git add prisma/migrations
git commit -m "Add database migrations"
git push origin main
```

#### On Production Server

**Step 1: Pull code**
```bash
ssh user@production-server
cd /var/www/my-app
git pull origin main
```

**Step 2: Install dependencies**
```bash
npm install
```

**Step 3: Apply migrations** ⚠️ **Important**

```bash
# ❌ NEVER use this in production
# npx prisma migrate dev

# ✅ ALWAYS use this
npx prisma migrate deploy
```

**Kya hota hai**:
- ✅ Only applies pending migrations
- ✅ Doesn't prompt for confirmation
- ✅ Safe for production
- ✅ Doesn't reset database

**Step 4: Generate Client**
```bash
npx prisma generate
```

**Step 5: Restart app**
```bash
pm2 restart my-app
# or
systemctl restart my-app
```

---

## 6. Troubleshooting Commands

### Problem 1: "Prisma Client not found"

**Error**:
```
Cannot find module '@prisma/client'
```

**Solution**:
```bash
npm install @prisma/client
npx prisma generate
```

---

### Problem 2: Schema out of sync with database

**Error**:
```
⚠ Drift detected: Your database schema is not in sync with your migration history
```

**Solution**:
```bash
# See what's different
npx prisma migrate diff \
  --from-schema-datamodel prisma/schema.prisma \
  --to-schema-datasource prisma/schema.prisma

# Fix: Create new migration
npx prisma migrate dev --name fix_drift
```

---

### Problem 3: Want to start fresh

**⚠️ WARNING: Deletes ALL data!**

```bash
# Reset entire database
npx prisma migrate reset

# Kya hota hai:
# 1. Drops database
# 2. Creates new database
# 3. Applies all migrations
# 4. Generates client
```

---

### Problem 4: Need to see generated SQL

```bash
# Don't apply, just see SQL
npx prisma migrate dev --create-only --name test_migration

# SQL file location
cat prisma/migrations/TIMESTAMP_test_migration/migration.sql
```

---

### Problem 5: Database exists, schema doesn't

**Scenario**: Kisi aur ne database bana diya, tum schema generate karna chahte ho

```bash
npx prisma db pull
```

**Kya hota hai**:
```
Introspecting database...
✔ Introspected 5 models

✔ Generated Prisma Client
```

**Schema file automatically update ho jayegi!**

---

## 7. Real Project Example - Complete Workflow

### Day 1: Project Start

```bash
# 1. Create project
mkdir my-saas-app
cd my-saas-app
npm init -y

# 2. Install Prisma
npm install prisma @prisma/client
npm install -D typescript @types/node

# 3. Initialize Prisma
npx prisma init

# 4. Configure .env
echo 'DATABASE_URL="postgresql://postgres:postgres@localhost:5432/saasdb"' > .env

# 5. Create schema
code prisma/schema.prisma
```

```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String
  createdAt DateTime @default(now())
}
```

```bash
# 6. Create database
npx prisma migrate dev --name init

# 7. Start coding!
```

---

### Day 5: Adding Organizations

```bash
# 1. Update schema
code prisma/schema.prisma
```

```prisma
model Organization {
  id      String @id @default(cuid())
  name    String
  members User[]
}

model User {
  id    String @id @default(cuid())
  email String @unique
  name  String
  orgId String
  org   Organization @relation(fields: [orgId], references: [id])
}
```

```bash
# 2. Create migration
npx prisma migrate dev --name add_organizations

# 3. Test in Studio
npx prisma studio

# 4. Use in code
```

```javascript
const org = await prisma.organization.create({
  data: {
    name: 'Acme Corp',
    members: {
      create: [
        { email: 'user1@acme.com', name: 'User 1' },
        { email: 'user2@acme.com', name: 'User 2' }
      ]
    }
  },
  include: { members: true }
})
```

---

### Week 2: Deploy to Production

```bash
# Local: Commit migrations
git add .
git commit -m "Add organizations"
git push origin main

# Production: SSH into server
ssh ubuntu@myserver.com
cd /var/www/my-saas-app

# Pull latest
git pull origin main

# Install deps
npm install

# Apply migrations (IMPORTANT!)
npx prisma migrate deploy

# Generate client
npx prisma generate

# Restart
pm2 restart saas-app

# Done! ✅
```

---

## 📋 Quick Command Reference

### Setup Commands
```bash
npx prisma init                    # Initialize Prisma in project
npx prisma generate               # Generate Prisma Client
```

### Development Commands
```bash
npx prisma migrate dev            # Create + apply migration
npx prisma migrate dev --name X   # With custom name
npx prisma db push                # Quick sync (no migration)
npx prisma studio                 # Open GUI
```

### Production Commands
```bash
npx prisma migrate deploy         # Apply migrations (prod)
npx prisma generate              # Generate client (prod)
```

### Database Commands
```bash
npx prisma db pull               # Pull schema from database
npx prisma db push               # Push schema to database
npx prisma migrate reset         # Reset database (⚠️ deletes data)
```

### Debugging Commands
```bash
npx prisma validate              # Check schema validity
npx prisma format                # Format schema file
npx prisma migrate diff          # Show schema differences
```

---

## ⚡ Pro Tips

### Tip 1: Add to package.json scripts

```json
{
  "scripts": {
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:deploy": "prisma migrate deploy",
    "db:studio": "prisma studio",
    "db:push": "prisma db push",
    "db:reset": "prisma migrate reset"
  }
}
```

**Now use**:
```bash
npm run db:migrate
npm run db:studio
```

---

### Tip 2: Pre-commit hook for schema validation

```bash
# Install husky
npm install -D husky

# Add pre-commit hook
npx husky add .husky/pre-commit "npx prisma validate"
```

---

### Tip 3: VS Code Extension

Install **Prisma** extension in VS Code:
- Syntax highlighting
- Auto-completion
- Formatting
- Linting

---

## 🎯 Summary: When to Use What

| Command | When | Where | Why |
|---------|------|-------|-----|
| `prisma init` | First time setup | Terminal | Creates schema + .env |
| `prisma generate` | After schema change | Terminal | Updates client types |
| `prisma migrate dev` | Schema changed (dev) | Terminal | Creates migration + applies |
| `prisma migrate deploy` | Deploy to production | Prod server | Applies migrations safely |
| `prisma studio` | View/edit data | Terminal | Visual database GUI |
| `prisma db push` | Quick prototyping | Terminal | Direct sync (no migration) |
| `prisma db pull` | Reverse engineer | Terminal | Generate schema from DB |
| `prisma migrate reset` | Start fresh | Terminal | ⚠️ Deletes all data |

---

## ✅ Workflow Checklist

### Starting New Feature
- [ ] `git checkout -b feature/new-feature`
- [ ] Update `schema.prisma`
- [ ] `npx prisma migrate dev --name add_feature`
- [ ] Test with `npx prisma studio`
- [ ] Write code
- [ ] Commit everything including migrations
- [ ] Create PR

### Deploying to Production
- [ ] Merge PR to main
- [ ] SSH to production server
- [ ] `git pull origin main`
- [ ] `npm install`
- [ ] `npx prisma migrate deploy` ⚠️
- [ ] `npx prisma generate`
- [ ] Restart app
- [ ] Verify deployment

---

**Ab tumhe pata chal gaya hoga kab, kaha aur kaise har command use karte hain! Practice karo aur master ban jao! 💪**
