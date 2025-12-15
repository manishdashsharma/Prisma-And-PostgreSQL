# Prisma & PostgreSQL: Complete Learning Guide

> **Goal**: Is guide ko padhne ke baad tum Prisma aur PostgreSQL ko puri tarah se samajh jaoge - theory se lekar practical implementation tak.

---

## Table of Contents

1. [Foundations - Understanding the Stack](#1-foundations)
2. [PostgreSQL Deep Dive](#2-postgresql-deep-dive)
3. [Prisma Architecture & Concepts](#3-prisma-architecture)
4. [Schema Design Mastery](#4-schema-design)
5. [Querying Like a Pro](#5-querying)
6. [Advanced Prisma Features](#6-advanced-features)
7. [Real-World Patterns](#7-real-world-patterns)
8. [Performance & Optimization](#8-performance)
9. [Production Best Practices](#9-production)

---

## 1. Foundations

### 1.1 What is a Database?

**Simple Answer**: Ek organized jagah jaha tumhara data store hota hai.

**Technical Answer**: Database ek system hai jo data ko structured format mein store karta hai aur tumhe efficiently read/write/update/delete karne deta hai.

**Real Example**:
```
Instagram app mein:
- Users ki information (name, email, password)
- Posts (images, captions, timestamps)
- Comments (text, user who commented)
- Likes (which user liked which post)

Yeh sab ek database mein store hota hai!
```

### 1.2 Why PostgreSQL? (Kyu PostgreSQL?)

**PostgreSQL ek relational database hai.** Matlab data tables mein store hota hai (Excel sheet jaisa).

#### Advantages:

1. **ACID Compliance** - Data consistency guarantee
   - **A**tomicity: Transaction ya toh pura hoga ya nahi hoga
   - **C**onsistency: Data hamesha valid state mein rahega
   - **I**solation: Parallel operations ek dusre ko affect nahi karenge
   - **D**urability: Ek baar save hua data kabhi lost nahi hoga

2. **Rich Data Types** - Simple string/number ke alawa:
   - JSON/JSONB (nested data store karo)
   - Arrays (list of values)
   - UUID (unique identifiers)
   - Timestamps with timezone
   - Geographic data (coordinates)

3. **Powerful Querying**:
   - Complex joins across multiple tables
   - Aggregations (count, sum, average)
   - Full-text search
   - Custom functions

4. **Open Source & Battle-Tested**:
   - Free hai
   - 30+ years old, super stable
   - Instagram, Spotify, Reddit use karte hain

#### When to Use PostgreSQL:

✅ **Use karo jab**:
- Financial data (banking, payments)
- User management systems
- E-commerce (orders, inventory)
- Analytics dashboards
- Data integrity important ho

❌ **Mat use karo jab**:
- Real-time gaming (use Redis)
- Simple caching (use Redis/Memcached)
- Unstructured documents (use MongoDB)
- File storage (use S3/Cloud Storage)

### 1.3 Why Prisma? (Kyu Prisma?)

**Problem**: Directly SQL likhna is hard and error-prone.

```sql
-- SQL Query (directly database se baat karna)
SELECT users.name, COUNT(posts.id) as post_count
FROM users
LEFT JOIN posts ON users.id = posts.user_id
WHERE users.created_at > '2024-01-01'
GROUP BY users.id, users.name
HAVING COUNT(posts.id) > 5;
```

Yeh complex hai, aur agar typo ho gaya toh runtime pe pata chalega.

**Solution**: Prisma (ORM - Object Relational Mapper)

```javascript
// Same query with Prisma (JavaScript mein)
const activeUsers = await prisma.user.findMany({
  where: {
    createdAt: { gt: new Date('2024-01-01') }
  },
  include: {
    posts: true
  },
  having: {
    posts: { _count: { gt: 5 } }
  }
});
```

#### Prisma ke Benefits:

1. **Type Safety** ✅
   ```typescript
   // TypeScript tumhe batayega agar galat field use kari
   const user = await prisma.user.findUnique({
     where: { id: '123' }
   });

   console.log(user.nam); // ❌ Error: Property 'nam' does not exist
   console.log(user.name); // ✅ Correct
   ```

2. **Auto-Completion** 🚀
   - IDE mein typing karte hi sare options dikhte hain
   - Galti ki chances kam

3. **Database Migrations** 📦
   - Schema changes automatically track hote hain
   - Rollback kar sakte ho
   - Team mein consistent database schema

4. **Prisma Studio** 👀
   - GUI tool to view/edit data
   - SQL nahi likhna padega

5. **Single Source of Truth** 📄
   - `schema.prisma` file mein sab kuch define
   - Database aur code dono sync mein

#### Prisma vs Other ORMs:

| Feature | Prisma | TypeORM | Sequelize |
|---------|--------|---------|-----------|
| Type Safety | ✅ Best | ⚠️ Good | ❌ Weak |
| Learning Curve | ✅ Easy | ⚠️ Medium | ⚠️ Medium |
| Performance | ✅ Fast | ✅ Fast | ⚠️ Slower |
| Migrations | ✅ Built-in | ✅ Built-in | ✅ Built-in |
| Active Class | ❌ No | ✅ Yes | ✅ Yes |

---

## 2. PostgreSQL Deep Dive

### 2.1 PostgreSQL Architecture

```
┌─────────────────────────────────────┐
│     Your Application (Node.js)      │
│                                     │
│  const user = await prisma.user...  │
└──────────────┬──────────────────────┘
               │ SQL Query
               ▼
┌─────────────────────────────────────┐
│         PostgreSQL Server           │
│  ┌───────────────────────────────┐  │
│  │   Query Parser & Optimizer    │  │
│  └───────────────┬───────────────┘  │
│                  │                   │
│  ┌───────────────▼───────────────┐  │
│  │      Execution Engine         │  │
│  └───────────────┬───────────────┘  │
│                  │                   │
│  ┌───────────────▼───────────────┐  │
│  │    Storage Engine (Disk)      │  │
│  │  ┌─────┐ ┌─────┐ ┌─────┐     │  │
│  │  │Table│ │Table│ │Table│     │  │
│  │  └─────┘ └─────┘ └─────┘     │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### 2.2 Tables & Relationships

**Table kya hai?**
Excel sheet jaisa - rows aur columns.

```
Users Table:
┌────┬──────────┬─────────────────┬──────────┐
│ id │   name   │      email      │   role   │
├────┼──────────┼─────────────────┼──────────┤
│  1 │ Rahul    │ rahul@xyz.com   │ ADMIN    │
│  2 │ Priya    │ priya@xyz.com   │ USER     │
│  3 │ Amit     │ amit@xyz.com    │ USER     │
└────┴──────────┴─────────────────┴──────────┘
```

**Relationships (Tables ko kaise connect karein)?**

#### 1. One-to-Many (1:N)

**Example**: Ek user ke **kai tasks** ho sakte hain, lekin ek task ka sirf **ek creator** hota hai.

```
User Table:                Task Table:
┌────┬────────┐           ┌────┬────────────┬──────────┐
│ id │  name  │           │ id │   title    │ userId   │
├────┼────────┤           ├────┼────────────┼──────────┤
│  1 │ Rahul  │◄─────────┤  1 │ Task A     │    1     │
│  2 │ Priya  │          ├────┼────────────┼──────────┤
└────┴────────┘          │  2 │ Task B     │    1     │
                          ├────┼────────────┼──────────┤
                          │  3 │ Task C     │    2     │
                          └────┴────────────┴──────────┘
                                             ▲
                          Foreign Key ──────┘
                          (links to User.id)
```

#### 2. Many-to-Many (N:M)

**Example**: Ek student **kai courses** le sakta hai, aur ek course mein **kai students** ho sakte hain.

```
Student Table:          Enrollment Table:         Course Table:
┌────┬────────┐        ┌─────────────┬──────────┐  ┌────┬──────────┐
│ id │  name  │        │ student_id  │ course_id│  │ id │   name   │
├────┼────────┤        ├─────────────┼──────────┤  ├────┼──────────┤
│  1 │ Rahul  │◄──────┤      1      │    101   ├─►│101 │ Math     │
│  2 │ Priya  │       ├─────────────┼──────────┤  │102 │ Physics  │
└────┴────────┘       │      1      │    102   │  └────┴──────────┘
                       ├─────────────┼──────────┤
                       │      2      │    101   │
                       └─────────────┴──────────┘
                       Join Table (junction table)
```

#### 3. One-to-One (1:1)

**Example**: Har user ka **ek profile** hai.

```
User Table:             Profile Table:
┌────┬────────┐        ┌────┬─────────┬─────────┐
│ id │  name  │        │ id │  bio    │ user_id │
├────┼────────┤        ├────┼─────────┼─────────┤
│  1 │ Rahul  │◄──────┤  1 │ "..."   │    1    │ (UNIQUE)
│  2 │ Priya  │◄──────┤  2 │ "..."   │    2    │ (UNIQUE)
└────┴────────┘        └────┴─────────┴─────────┘
```

### 2.3 Indexes (Speed ke liye)

**Problem**: Large table mein data dhoondhna slow hai.

```
// Without Index: 1 million rows mein search
SELECT * FROM users WHERE email = 'rahul@xyz.com';
// Time: 2000ms ❌
```

**Solution**: Index create karo (book ka index page jaisa)

```sql
CREATE INDEX idx_users_email ON users(email);

-- Now same query
SELECT * FROM users WHERE email = 'rahul@xyz.com';
-- Time: 5ms ✅
```

**Prisma mein**:
```prisma
model User {
  id    String @id
  email String @unique  // Automatically creates index
  name  String

  @@index([name])  // Custom index
}
```

**Kab use karein?**:
- WHERE clause mein frequently use hone wale columns
- Foreign keys
- Sorting/Ordering columns

**Kab nahi use karein?**:
- Har column pe (storage waste)
- Frequently update hone wale columns (slow writes)

### 2.4 Transactions

**Kya hai?**: Multiple operations ko ek group mein execute karna - ya toh sab successful honge ya koi bhi nahi.

**Real Example**: Bank transfer
```javascript
// ❌ Without Transaction (Dangerous!)
await prisma.account.update({
  where: { id: 'rahul' },
  data: { balance: { decrement: 1000 } }  // -1000 from Rahul
});
// 💥 Server crash yaha! Rahul ke paise gaye but Priya ko mile nahi!

await prisma.account.update({
  where: { id: 'priya' },
  data: { balance: { increment: 1000 } }  // +1000 to Priya
});
```

```javascript
// ✅ With Transaction (Safe!)
await prisma.$transaction([
  prisma.account.update({
    where: { id: 'rahul' },
    data: { balance: { decrement: 1000 } }
  }),
  prisma.account.update({
    where: { id: 'priya' },
    data: { balance: { increment: 1000 } }
  })
]);
// Dono successful honge ya dono fail - in between state nahi!
```

---

## 3. Prisma Architecture

### 3.1 Prisma Components

```
┌──────────────────────────────────────────┐
│         Your Application                 │
│                                          │
│   import { PrismaClient } from '@prisma..│
│   const prisma = new PrismaClient()     │
│   await prisma.user.findMany()          │
└────────────┬─────────────────────────────┘
             │
             ▼
┌──────────────────────────────────────────┐
│      Prisma Client (Generated)           │
│  - Type-safe queries                     │
│  - Auto-completion                       │
│  - Converts JS to SQL                    │
└────────────┬─────────────────────────────┘
             │
             ▼
┌──────────────────────────────────────────┐
│         Prisma Engine (Rust)             │
│  - Query optimization                    │
│  - Connection pooling                    │
│  - SQL generation                        │
└────────────┬─────────────────────────────┘
             │
             ▼
┌──────────────────────────────────────────┐
│      PostgreSQL Database                 │
└──────────────────────────────────────────┘
```

### 3.2 Prisma Schema File

**Location**: `prisma/schema.prisma`

Yeh file hai tumhari database ka blueprint.

```prisma
// Generator: Kaun sa client generate karna hai
generator client {
  provider = "prisma-client-js"
  // Output path (optional)
  output   = "../node_modules/@prisma/client"
}

// Datasource: Kaun sa database use kar rahe ho
datasource db {
  provider = "postgresql"  // postgresql, mysql, sqlite, mongodb
  url      = env("DATABASE_URL")  // .env file se
}

// Models: Tumhare database tables
model User {
  id    String @id @default(cuid())
  email String @unique
  name  String
}
```

### 3.3 Prisma Client Generation

**Kab generate hota hai?**:
```bash
# Manual generation
npx prisma generate

# Auto-generate on these commands:
npx prisma migrate dev
npm install  # if prisma is a dependency
```

**Kya hota hai?**:
1. Schema file padhi jati hai
2. TypeScript types generate hote hain
3. Query methods create hote hain
4. `node_modules/@prisma/client` mein save hota hai

**Generated Code Example**:
```typescript
// You write in schema.prisma:
model User {
  id   String @id
  name String
}

// Prisma generates (automatically):
class User {
  id: string
  name: string
}

class UserDelegate {
  findMany(): Promise<User[]>
  findUnique(args: { where: { id: string }}): Promise<User | null>
  create(args: { data: { name: string }}): Promise<User>
  // ... and many more
}
```

---

## 4. Schema Design Mastery

### 4.1 Data Types Deep Dive

#### String Types
```prisma
model Example {
  // VARCHAR (limited length, faster)
  shortText String @db.VarChar(255)

  // TEXT (unlimited length, slower)
  longText  String @db.Text

  // CHAR (fixed length, padded)
  code      String @db.Char(10)
}
```

**Kab kya use karein?**:
- `VarChar`: Emails, usernames, titles
- `Text`: Descriptions, blog posts
- `Char`: Country codes, fixed IDs

#### Number Types
```prisma
model Product {
  // INTEGER (-2B to +2B)
  quantity   Int

  // BIGINT (huge numbers)
  views      BigInt

  // DECIMAL (exact decimals for money)
  price      Decimal  @db.Decimal(10, 2)  // 10 digits, 2 after decimal

  // FLOAT (approximate decimals)
  rating     Float
}
```

**Important**: Money ke liye **always** `Decimal` use karo, `Float` nahi!
```javascript
// ❌ Float problem
0.1 + 0.2 = 0.30000000000000004  // JavaScript

// ✅ Decimal solution
price: new Prisma.Decimal('0.1').plus('0.2')  // Exactly 0.3
```

#### Date & Time
```prisma
model Event {
  // Date + Time
  createdAt  DateTime @default(now())

  // Auto-update on changes
  updatedAt  DateTime @updatedAt

  // Only Date (no time)
  birthDate  DateTime @db.Date

  // Only Time (no date)
  startTime  DateTime @db.Time
}
```

#### JSON (Flexible Data)
```prisma
model User {
  id       String @id
  metadata Json   // Any structure
}
```

```javascript
// Store any data
await prisma.user.create({
  data: {
    id: '1',
    metadata: {
      preferences: { theme: 'dark' },
      lastSeen: '2024-01-01',
      tags: ['admin', 'verified']
    }
  }
});

// Query JSON fields (PostgreSQL only)
const darkModeUsers = await prisma.user.findMany({
  where: {
    metadata: {
      path: ['preferences', 'theme'],
      equals: 'dark'
    }
  }
});
```

#### Enums (Fixed Choices)
```prisma
enum UserRole {
  ADMIN
  USER
  MODERATOR
}

model User {
  id   String   @id
  role UserRole @default(USER)
}
```

**Benefits**:
- Type safety (galat value nahi de sakte)
- Database-level validation
- Auto-completion

### 4.2 Attributes & Modifiers

#### Field Attributes

```prisma
model User {
  // @id - Primary key
  id        String   @id @default(cuid())

  // @unique - No duplicates allowed
  email     String   @unique

  // @default - Default value if not provided
  role      String   @default("USER")
  createdAt DateTime @default(now())

  // @updatedAt - Auto-update on changes
  updatedAt DateTime @updatedAt

  // @map - Different name in database
  firstName String   @map("first_name")

  // @db - Database-specific type
  age       Int      @db.SmallInt
}
```

#### Model Attributes

```prisma
model User {
  id    String @id
  email String
  name  String
  age   Int

  // @@unique - Composite unique (combination must be unique)
  @@unique([email, name])

  // @@index - Create index for faster queries
  @@index([name])
  @@index([age, name])  // Composite index

  // @@map - Different table name in database
  @@map("users_table")
}
```

### 4.3 Relations in Detail

#### One-to-Many Setup

```prisma
model User {
  id    String @id @default(cuid())
  name  String

  // This side: Define array of posts
  posts Post[]  // Virtual field (doesn't exist in DB)
}

model Post {
  id      String @id @default(cuid())
  title   String

  // This side: Define foreign key + relation
  userId  String       // Real column in database
  user    User @relation(fields: [userId], references: [id])
  //              ▲            ▲                    ▲
  //              |            |                    |
  //        Relation name  FK column           User's PK
}
```

**Database mein kya hota hai**:
```sql
-- User table
CREATE TABLE "User" (
  "id" TEXT PRIMARY KEY,
  "name" TEXT NOT NULL
);

-- Post table
CREATE TABLE "Post" (
  "id" TEXT PRIMARY KEY,
  "title" TEXT NOT NULL,
  "userId" TEXT NOT NULL,
  FOREIGN KEY ("userId") REFERENCES "User"("id")
);
```

#### Many-to-Many Setup

```prisma
model Student {
  id      String   @id @default(cuid())
  name    String
  courses Course[]  // Virtual: connects to join table
}

model Course {
  id       String    @id @default(cuid())
  name     String
  students Student[]  // Virtual: connects to join table
}
```

**Prisma automatically creates join table**:
```sql
-- _CourseToStudent (auto-generated)
CREATE TABLE "_CourseToStudent" (
  "A" TEXT NOT NULL,  -- Course id
  "B" TEXT NOT NULL,  -- Student id
  FOREIGN KEY ("A") REFERENCES "Course"("id"),
  FOREIGN KEY ("B") REFERENCES "Student"("id")
);
```

**Explicit Many-to-Many** (when you need extra fields):
```prisma
model Student {
  id          String       @id
  enrollments Enrollment[]
}

model Course {
  id          String       @id
  enrollments Enrollment[]
}

model Enrollment {
  studentId  String
  student    Student  @relation(fields: [studentId], references: [id])

  courseId   String
  course     Course   @relation(fields: [courseId], references: [id])

  // Extra fields
  enrolledAt DateTime @default(now())
  grade      String?

  @@id([studentId, courseId])  // Composite primary key
}
```

#### Relation Actions (onDelete, onUpdate)

```prisma
model Post {
  id       String @id
  userId   String
  user     User   @relation(fields: [userId], references: [id], onDelete: Cascade)
  //                                                              ▲
  // Cascade: Delete user → all their posts deleted
  // SetNull: Delete user → userId becomes NULL
  // Restrict: Delete user → Error (can't delete if posts exist)
  // NoAction: Same as Restrict
  // SetDefault: Delete user → userId = default value
}
```

---

## 5. Querying Like a Pro

### 5.1 CRUD Operations (Complete)

#### CREATE

**Simple Create**:
```javascript
const user = await prisma.user.create({
  data: {
    email: 'rahul@example.com',
    name: 'Rahul'
  }
});
```

**Create with Relations**:
```javascript
// Create user + profile in one go
const userWithProfile = await prisma.user.create({
  data: {
    email: 'rahul@example.com',
    name: 'Rahul',
    profile: {
      create: {
        bio: 'Software Engineer',
        website: 'rahul.dev'
      }
    }
  },
  include: {
    profile: true  // Return created profile too
  }
});
```

**Create Multiple (Bulk Insert)**:
```javascript
const users = await prisma.user.createMany({
  data: [
    { email: 'user1@example.com', name: 'User 1' },
    { email: 'user2@example.com', name: 'User 2' },
    { email: 'user3@example.com', name: 'User 3' }
  ],
  skipDuplicates: true  // Skip if email already exists
});
console.log(`${users.count} users created`);
```

#### READ

**Find One**:
```javascript
// By unique field (id, email with @unique)
const user = await prisma.user.findUnique({
  where: { email: 'rahul@example.com' }
});
// Returns: User object or null

// Find first matching
const firstAdmin = await prisma.user.findFirst({
  where: { role: 'ADMIN' }
});
```

**Find Many**:
```javascript
// All users
const allUsers = await prisma.user.findMany();

// With filters
const activeUsers = await prisma.user.findMany({
  where: {
    isActive: true,
    createdAt: {
      gte: new Date('2024-01-01')  // >= 2024
    }
  },
  orderBy: {
    name: 'asc'  // Alphabetical
  },
  take: 10,  // Limit 10
  skip: 20   // Offset 20 (for pagination)
});
```

**Select Specific Fields**:
```javascript
// Only get email and name
const users = await prisma.user.findMany({
  select: {
    email: true,
    name: true
    // id won't be returned
  }
});
```

**Include Relations**:
```javascript
const userWithPosts = await prisma.user.findUnique({
  where: { id: 'user-id' },
  include: {
    posts: true,  // All posts
    profile: true  // Profile
  }
});

// Nested include
const userWithEverything = await prisma.user.findUnique({
  where: { id: 'user-id' },
  include: {
    posts: {
      include: {
        comments: true  // Posts with their comments
      }
    }
  }
});
```

#### UPDATE

**Update One**:
```javascript
const updated = await prisma.user.update({
  where: { id: 'user-id' },
  data: {
    name: 'New Name'
  }
});
```

**Update with Number Operations**:
```javascript
await prisma.post.update({
  where: { id: 'post-id' },
  data: {
    views: { increment: 1 },      // views = views + 1
    likes: { decrement: 2 },      // likes = likes - 2
    shares: { multiply: 2 },      // shares = shares * 2
    score: { divide: 2 },         // score = score / 2
    rating: { set: 5 }            // rating = 5
  }
});
```

**Update Many**:
```javascript
// Update all inactive users
const result = await prisma.user.updateMany({
  where: { isActive: false },
  data: { status: 'ARCHIVED' }
});
console.log(`${result.count} users updated`);
```

**Upsert (Update or Create)**:
```javascript
const user = await prisma.user.upsert({
  where: { email: 'rahul@example.com' },
  update: { name: 'Rahul Updated' },      // If exists, update
  create: { email: 'rahul@example.com', name: 'Rahul New' }  // If not exists, create
});
```

#### DELETE

**Delete One**:
```javascript
const deleted = await prisma.user.delete({
  where: { id: 'user-id' }
});
```

**Delete Many**:
```javascript
const result = await prisma.user.deleteMany({
  where: {
    createdAt: {
      lt: new Date('2023-01-01')  // Before 2023
    }
  }
});
console.log(`${result.count} users deleted`);
```

### 5.2 Advanced Filtering

#### Comparison Operators

```javascript
await prisma.post.findMany({
  where: {
    views: { gt: 1000 },           // Greater than
    likes: { gte: 100 },           // Greater than or equal
    shares: { lt: 50 },            // Less than
    comments: { lte: 20 },         // Less than or equal
    rating: { equals: 5 },         // Equals (default)
    status: { not: 'DRAFT' },      // Not equals
    category: { in: ['Tech', 'News'] },  // In array
    tag: { notIn: ['spam', 'ads'] }      // Not in array
  }
});
```

#### String Filters

```javascript
await prisma.user.findMany({
  where: {
    name: { contains: 'rahul' },         // Like '%rahul%'
    email: { startsWith: 'admin' },      // Like 'admin%'
    bio: { endsWith: '.com' },           // Like '%.com'
    username: { not: { contains: 'test' } },  // Not like '%test%'

    // Case-insensitive (PostgreSQL only)
    name: {
      contains: 'RAHUL',
      mode: 'insensitive'
    }
  }
});
```

#### Logical Operators (AND, OR, NOT)

```javascript
// AND (default)
await prisma.user.findMany({
  where: {
    role: 'ADMIN',
    isActive: true  // Both conditions must be true
  }
});

// OR
await prisma.user.findMany({
  where: {
    OR: [
      { role: 'ADMIN' },
      { role: 'MODERATOR' }
    ]
  }
});

// Complex: (Admin OR Moderator) AND Active
await prisma.user.findMany({
  where: {
    AND: [
      {
        OR: [
          { role: 'ADMIN' },
          { role: 'MODERATOR' }
        ]
      },
      { isActive: true }
    ]
  }
});

// NOT
await prisma.user.findMany({
  where: {
    NOT: {
      role: 'BANNED'
    }
  }
});
```

#### Relation Filters

```javascript
// Users who have at least one post
await prisma.user.findMany({
  where: {
    posts: {
      some: {}  // some = at least one
    }
  }
});

// Users with NO posts
await prisma.user.findMany({
  where: {
    posts: {
      none: {}  // none = zero
    }
  }
});

// Users where ALL posts are published
await prisma.user.findMany({
  where: {
    posts: {
      every: {
        published: true
      }
    }
  }
});

// Users with posts having >100 likes
await prisma.user.findMany({
  where: {
    posts: {
      some: {
        likes: { gt: 100 }
      }
    }
  }
});
```

### 5.3 Sorting & Pagination

#### Sorting

```javascript
// Single field
await prisma.user.findMany({
  orderBy: { name: 'asc' }  // or 'desc'
});

// Multiple fields
await prisma.post.findMany({
  orderBy: [
    { isPinned: 'desc' },  // Pinned first
    { likes: 'desc' },     // Then by likes
    { createdAt: 'desc' }  // Then newest
  ]
});

// By relation count
await prisma.user.findMany({
  orderBy: {
    posts: {
      _count: 'desc'  // Users with most posts first
    }
  }
});
```

#### Pagination

**Offset Pagination** (Page 1, 2, 3...):
```javascript
const page = 2;
const pageSize = 20;

const users = await prisma.user.findMany({
  skip: (page - 1) * pageSize,  // Skip first 20
  take: pageSize,               // Take next 20
  orderBy: { createdAt: 'desc' }
});

// Get total count
const total = await prisma.user.count();
const totalPages = Math.ceil(total / pageSize);
```

**Cursor Pagination** (Better for large datasets):
```javascript
// First page
const firstPage = await prisma.user.findMany({
  take: 10,
  orderBy: { id: 'asc' }
});

const lastUser = firstPage[firstPage.length - 1];

// Next page
const nextPage = await prisma.user.findMany({
  take: 10,
  skip: 1,  // Skip the cursor
  cursor: { id: lastUser.id },
  orderBy: { id: 'asc' }
});
```

---

## 6. Advanced Features

### 6.1 Aggregations

**Count**:
```javascript
// Total users
const totalUsers = await prisma.user.count();

// Count with filter
const activeUsers = await prisma.user.count({
  where: { isActive: true }
});
```

**Aggregate (Sum, Avg, Min, Max)**:
```javascript
const stats = await prisma.order.aggregate({
  _sum: { total: true },      // Total sales
  _avg: { total: true },      // Average order value
  _min: { total: true },      // Smallest order
  _max: { total: true },      // Largest order
  _count: { id: true },       // Number of orders
  where: {
    status: 'COMPLETED'
  }
});

console.log(stats);
// {
//   _sum: { total: 50000 },
//   _avg: { total: 500 },
//   _min: { total: 10 },
//   _max: { total: 5000 },
//   _count: { id: 100 }
// }
```

**Group By**:
```javascript
// Orders grouped by status
const ordersByStatus = await prisma.order.groupBy({
  by: ['status'],
  _sum: { total: true },
  _count: { id: true }
});

// [
//   { status: 'PENDING', _sum: { total: 10000 }, _count: { id: 20 } },
//   { status: 'COMPLETED', _sum: { total: 50000 }, _count: { id: 100 } }
// ]

// With having (filter groups)
const highValueStatuses = await prisma.order.groupBy({
  by: ['status'],
  _sum: { total: true },
  having: {
    total: {
      _sum: { gt: 1000 }  // Only groups with sum > 1000
    }
  }
});
```

### 6.2 Transactions

**Sequential Operations**:
```javascript
const result = await prisma.$transaction([
  prisma.user.create({ data: { email: 'user1@example.com', name: 'User 1' } }),
  prisma.user.create({ data: { email: 'user2@example.com', name: 'User 2' } }),
  prisma.profile.create({ data: { bio: 'Bio', userId: 'some-id' } })
]);
// All succeed or all fail
```

**Interactive Transactions** (for complex logic):
```javascript
await prisma.$transaction(async (tx) => {
  // Get user
  const user = await tx.user.findUnique({
    where: { id: 'user-id' }
  });

  if (!user) throw new Error('User not found');

  // Update user
  await tx.user.update({
    where: { id: user.id },
    data: { credits: { decrement: 100 } }
  });

  // Create order
  await tx.order.create({
    data: {
      userId: user.id,
      amount: 100
    }
  });

  // All operations in one transaction
});
```

### 6.3 Raw SQL Queries

**When to use**: Complex queries that Prisma can't express.

**$queryRaw** (for SELECT):
```javascript
// Get users with post count
const users = await prisma.$queryRaw`
  SELECT u.*, COUNT(p.id) as post_count
  FROM "User" u
  LEFT JOIN "Post" p ON u.id = p."userId"
  GROUP BY u.id
`;
```

**$executeRaw** (for INSERT/UPDATE/DELETE):
```javascript
const updated = await prisma.$executeRaw`
  UPDATE "User"
  SET credits = credits + 100
  WHERE "isActive" = true
`;
console.log(`${updated} rows updated`);
```

**⚠️ SQL Injection Prevention**:
```javascript
// ❌ Unsafe (vulnerable to SQL injection)
const email = userInput;
await prisma.$queryRaw`SELECT * FROM "User" WHERE email = '${email}'`;

// ✅ Safe (parameterized)
await prisma.$queryRaw`SELECT * FROM "User" WHERE email = ${email}`;
```

### 6.4 Middleware (Hooks)

**Use case**: Log all queries, soft deletes, auto-encrypt fields.

```javascript
// Soft Delete middleware
prisma.$use(async (params, next) => {
  // Before query executes
  if (params.model === 'User') {
    if (params.action === 'delete') {
      // Change delete to update
      params.action = 'update';
      params.args.data = { deletedAt: new Date() };
    }

    if (params.action === 'findMany' || params.action === 'findUnique') {
      // Filter out soft-deleted
      params.args.where = {
        ...params.args.where,
        deletedAt: null
      };
    }
  }

  // Execute query
  return next(params);
});
```

**Logging middleware**:
```javascript
prisma.$use(async (params, next) => {
  const before = Date.now();
  const result = await next(params);
  const after = Date.now();

  console.log(`Query ${params.model}.${params.action} took ${after - before}ms`);
  return result;
});
```

---

## 7. Real-World Patterns

### 7.1 Soft Deletes

**Schema**:
```prisma
model User {
  id        String    @id
  email     String
  deletedAt DateTime?  // NULL = active, Date = deleted
}
```

**Implementation**:
```javascript
// Soft delete
await prisma.user.update({
  where: { id: 'user-id' },
  data: { deletedAt: new Date() }
});

// Find only active users
const activeUsers = await prisma.user.findMany({
  where: { deletedAt: null }
});

// Restore
await prisma.user.update({
  where: { id: 'user-id' },
  data: { deletedAt: null }
});
```

### 7.2 Optimistic Locking

**Problem**: Prevent concurrent updates from overwriting each other.

**Schema**:
```prisma
model Product {
  id       String @id
  name     String
  stock    Int
  version  Int    @default(0)  // Version number
}
```

**Implementation**:
```javascript
async function updateStock(productId, quantityChange) {
  const product = await prisma.product.findUnique({
    where: { id: productId }
  });

  const updated = await prisma.product.updateMany({
    where: {
      id: productId,
      version: product.version  // Only update if version matches
    },
    data: {
      stock: { increment: quantityChange },
      version: { increment: 1 }
    }
  });

  if (updated.count === 0) {
    throw new Error('Concurrent update detected, please retry');
  }
}
```

### 7.3 Multi-Tenancy

**Strategy 1: Separate Databases** (best isolation)
```javascript
const tenant1Prisma = new PrismaClient({
  datasources: { db: { url: 'postgresql://...tenant1...' } }
});

const tenant2Prisma = new PrismaClient({
  datasources: { db: { url: 'postgresql://...tenant2...' } }
});
```

**Strategy 2: Tenant ID in Every Table** (cost-effective)
```prisma
model User {
  id       String @id
  tenantId String
  email    String

  @@unique([tenantId, email])
  @@index([tenantId])
}
```

```javascript
// Always filter by tenantId
const users = await prisma.user.findMany({
  where: { tenantId: 'tenant-123' }
});
```

### 7.4 Audit Logs

**Schema**:
```prisma
model AuditLog {
  id        String   @id @default(cuid())
  userId    String
  action    String   // CREATE, UPDATE, DELETE
  tableName String
  recordId  String
  oldData   Json?
  newData   Json?
  createdAt DateTime @default(now())
}
```

**Middleware**:
```javascript
prisma.$use(async (params, next) => {
  const result = await next(params);

  if (['create', 'update', 'delete'].includes(params.action)) {
    await prisma.auditLog.create({
      data: {
        userId: getCurrentUserId(),
        action: params.action.toUpperCase(),
        tableName: params.model,
        recordId: params.args.where?.id,
        newData: params.args.data
      }
    });
  }

  return result;
});
```

---

## 8. Performance & Optimization

### 8.1 Connection Pooling

**Problem**: Database connections are expensive to create.

**Solution**: Reuse connections from a pool.

```javascript
// ❌ Bad: New client for every request
app.get('/users', async (req, res) => {
  const prisma = new PrismaClient();  // New connection!
  const users = await prisma.user.findMany();
  res.json(users);
});

// ✅ Good: Single global instance
const prisma = new PrismaClient();

app.get('/users', async (req, res) => {
  const users = await prisma.user.findMany();
  res.json(users);
});
```

**Configure Pool Size**:
```env
DATABASE_URL="postgresql://user:pass@localhost:5432/db?connection_limit=10"
```

### 8.2 N+1 Query Problem

**Problem**: Multiple queries for related data.

```javascript
// ❌ N+1 Problem
const users = await prisma.user.findMany();  // 1 query

for (const user of users) {
  const posts = await prisma.post.findMany({  // N queries!
    where: { userId: user.id }
  });
  console.log(`${user.name} has ${posts.length} posts`);
}
// Total: 1 + N queries (100 users = 101 queries)
```

**Solution**: Use `include`.

```javascript
// ✅ Fixed: Single query with JOIN
const users = await prisma.user.findMany({
  include: {
    posts: true
  }
});  // 1 query

for (const user of users) {
  console.log(`${user.name} has ${user.posts.length} posts`);
}
// Total: 1 query
```

### 8.3 Select Only What You Need

```javascript
// ❌ Bad: Fetching all fields (large payload)
const users = await prisma.user.findMany();

// ✅ Good: Only needed fields
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true
    // email, password, bio, etc. not fetched
  }
});
```

### 8.4 Pagination for Large Datasets

```javascript
// ❌ Bad: Fetch all records (OOM for large data)
const allPosts = await prisma.post.findMany();  // 1 million records!

// ✅ Good: Paginate
const posts = await prisma.post.findMany({
  take: 20,
  skip: (page - 1) * 20
});
```

### 8.5 Indexes

```prisma
model User {
  id    String @id
  email String @unique  // Auto-indexed
  name  String
  age   Int

  // Add index for frequent WHERE clauses
  @@index([age])
  @@index([name, age])  // Composite
}
```

**Check Query Performance**:
```javascript
// Enable query logging
const prisma = new PrismaClient({
  log: ['query', 'info', 'warn', 'error']
});

// Prisma will log:
// prisma:query SELECT ... FROM "User" WHERE ... (15ms)
```

---

## 9. Production Best Practices

### 9.1 Environment Variables

```env
# .env
DATABASE_URL="postgresql://user:pass@localhost:5432/db"

# Production .env
DATABASE_URL="postgresql://user:pass@prod-server.com:5432/db?sslmode=require"
```

### 9.2 Error Handling

```javascript
try {
  const user = await prisma.user.create({
    data: { email: 'duplicate@example.com' }
  });
} catch (error) {
  if (error.code === 'P2002') {
    // Unique constraint violation
    throw new Error('Email already exists');
  }
  throw error;
}
```

**Common Error Codes**:
- `P2002`: Unique constraint failed
- `P2025`: Record not found
- `P2003`: Foreign key constraint failed

### 9.3 Migrations in Production

```bash
# Never use migrate dev in production!
# ❌ npx prisma migrate dev

# Use migrate deploy
# ✅ npx prisma migrate deploy
```

### 9.4 Monitoring

```javascript
// Log slow queries
prisma.$use(async (params, next) => {
  const start = Date.now();
  const result = await next(params);
  const duration = Date.now() - start;

  if (duration > 1000) {  // > 1 second
    console.warn(`Slow query: ${params.model}.${params.action} took ${duration}ms`);
  }

  return result;
});
```

### 9.5 Backup Strategy

```bash
# Backup PostgreSQL
pg_dump -U postgres -d mydb > backup.sql

# Restore
psql -U postgres -d mydb < backup.sql
```

---

## 10. Common Patterns in Your Project

### 10.1 User-Task Relationship (from your Workbench)

```prisma
model User {
  id            String @id @default(cuid())
  email         String @unique
  name          String

  createdTasks  Task[] @relation("CreatedBy")
  assignedTasks Task[] @relation("AssignedTo")
}

model Task {
  id         String @id @default(cuid())
  title      String

  creatorId  String
  creator    User @relation("CreatedBy", fields: [creatorId], references: [id])

  assigneeId String
  assignee   User @relation("AssignedTo", fields: [assigneeId], references: [id])
}
```

**Usage**:
```javascript
// Create task with creator and assignee
const task = await prisma.task.create({
  data: {
    title: 'Fix bug',
    creator: { connect: { id: rahulId } },
    assignee: { connect: { id: priyaId } }
  }
});

// Get user's created tasks
const rahulTasks = await prisma.user.findUnique({
  where: { id: rahulId },
  include: {
    createdTasks: true,
    assignedTasks: true
  }
});
```

### 10.2 Health Check Pattern

```javascript
// Check database connectivity
export async function checkDatabaseHealth() {
  try {
    await prisma.$queryRaw`SELECT 1`;
    return { status: 'healthy', latency: 10 };
  } catch (error) {
    return { status: 'unhealthy', error: error.message };
  }
}
```

---

## Summary Checklist

✅ **You should now understand**:
- Why PostgreSQL and Prisma are used
- How to design schemas with proper relationships
- All CRUD operations
- Advanced filtering and querying
- Transactions and raw SQL
- Performance optimization
- Production best practices

✅ **Next Steps**:
1. Create your own schema for a project
2. Practice complex queries
3. Build a full CRUD API
4. Deploy to production

---

## Quick Reference

### Common Commands
```bash
# Generate Prisma Client
npx prisma generate

# Create migration
npx prisma migrate dev --name migration_name

# Apply migrations (production)
npx prisma migrate deploy

# Open Prisma Studio
npx prisma studio

# Reset database (⚠️ deletes all data)
npx prisma migrate reset
```

### Useful Queries Cheatsheet
```javascript
// Find
prisma.model.findUnique({ where: { id } })
prisma.model.findFirst({ where: { ... } })
prisma.model.findMany({ where, orderBy, take, skip })

// Create
prisma.model.create({ data: { ... } })
prisma.model.createMany({ data: [...] })

// Update
prisma.model.update({ where, data })
prisma.model.updateMany({ where, data })
prisma.model.upsert({ where, update, create })

// Delete
prisma.model.delete({ where })
prisma.model.deleteMany({ where })

// Aggregate
prisma.model.count({ where })
prisma.model.aggregate({ _sum, _avg, _min, _max, _count })
prisma.model.groupBy({ by, _sum, having })
```

---

**Yeh comprehensive guide hai! Ab tum Prisma aur PostgreSQL ko achhe se samajh gaye hoge. Questions ho toh pucho!** 🚀
