# Web App Perangkat Pembelajaran OBE Berbasis AI - Dokumentasi Lengkap

***

## BAGIAN 1: QUICK START GUIDE

### 1.1 Persyaratan Sistem

* **Node.js**: v18.0 atau lebih baru

* **npm**: v9.0 atau lebih baru

* **MongoDB**: v5.0 atau lebih baru (cloud: MongoDB Atlas)

* **OpenAI API Key**: <https://platform.openai.com/api-keys>

* **Git**: untuk version control

* **Visual Studio Code**: recommended editor

### 1.2 Instalasi Lokal (3 Langkah)

**Langkah 1: Clone & Setup Project**

```bash
# Clone repository
git clone https://github.com/yourusername/obe-learning-platform.git
cd obe-learning-platform

# Install dependencies
npm install
cd apps/backend && npm install
cd ../frontend && npm install
cd ../..
```

**Langkah 2: Setup Environment Variables**

Buat file `.env.local` di root project:

```bash
# Backend (.env di apps/backend)
DATABASE_URL="mongodb+srv://username:password@cluster.mongodb.net/obe-learning"
OPENAI_API_KEY="sk-your-api-key-here"
JWT_SECRET="your-secret-key-min-32-chars"
NODE_ENV="development"
PORT=3001

# Frontend (.env.local di apps/frontend)
NEXT_PUBLIC_API_URL="http://localhost:3001/api"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

**Langkah 3: Setup Database & Run**

```bash
# Setup database
cd apps/backend
npx prisma migrate dev --name init
npx prisma db seed

# Terminal 1: Run backend
npm run dev

# Terminal 2: Run frontend
cd ../frontend
npm run dev

# Akses: http://localhost:3000
```

### 1.3 Running di Localhost

```bash
# Dari root project, jalankan kedua service
npm run dev

# Output:
# Frontend: http://localhost:3000
# Backend: http://localhost:3001/api
# API Docs: http://localhost:3001/api/docs
```

### 1.4 Deployment ke Vercel

```bash
# Login ke Vercel
npm install -g vercel
vercel login

# Deploy frontend
cd apps/frontend
vercel

# Deploy backend (gunakan serverless functions)
cd ../backend
vercel

# Set environment variables di Vercel dashboard
# DATABASE_URL, OPENAI_API_KEY, JWT_SECRET
```

***

## BAGIAN 2: BACKEND (Node.js + Express)

### 2.1 package.json

```json
{
  "name": "obe-learning-backend",
  "version": "1.0.0",
  "description": "Backend API untuk OBE Learning Platform",
  "main": "dist/server.js",
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "prisma:migrate": "prisma migrate dev",
    "prisma:seed": "ts-node prisma/seed.ts",
    "lint": "eslint src --ext .ts",
    "format": "prettier --write src"
  },
  "dependencies": {
    "express": "^4.18.2",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1",
    "jsonwebtoken": "^9.1.0",
    "bcryptjs": "^2.4.3",
    "@prisma/client": "^5.3.1",
    "openai": "^4.11.1",
    "multer": "^1.4.5-lts.1",
    "pdfkit": "^0.13.0",
    "docx": "^8.5.0",
    "joi": "^17.11.0",
    "axios": "^1.5.0",
    "helmet": "^7.0.0",
    "express-rate-limit": "^7.0.0"
  },
  "devDependencies": {
    "@types/express": "^4.17.20",
    "@types/node": "^20.8.0",
    "@types/jsonwebtoken": "^9.0.4",
    "typescript": "^5.2.2",
    "tsx": "^3.14.0",
    "ts-node": "^10.9.1",
    "prisma": "^5.3.1",
    "prettier": "^3.0.3",
    "eslint": "^8.50.0",
    "@typescript-eslint/eslint-plugin": "^6.7.4"
  }
}
```

### 2.2 server.ts

```typescript
import express, { Express, Request, Response, NextFunction } from 'express';
import cors from 'cors';
import helmet from 'helmet';
import rateLimit from 'express-rate-limit';
import dotenv from 'dotenv';
import { PrismaClient } from '@prisma/client';

// Routes
import authRoutes from './routes/auth';
import courseRoutes from './routes/courses';
import generateRoutes from './routes/generate';
import exportRoutes from './routes/export';

dotenv.config();

const app: Express = express();
const prisma = new PrismaClient();

// Middleware
app.use(helmet());
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:3000',
  credentials: true,
}));
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ limit: '10mb', extended: true }));

// Rate limiting
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
});
app.use('/api/', limiter);

// Health check
app.get('/health', (req: Request, res: Response) => {
  res.json({ status: 'OK', timestamp: new Date().toISOString() });
});

// Routes
app.use('/api/auth', authRoutes);
app.use('/api/courses', courseRoutes);
app.use('/api/generate', generateRoutes);
app.use('/api/export', exportRoutes);

// Error handling middleware
app.use((err: any, req: Request, res: Response, next: NextFunction) => {
  console.error(err);
  res.status(err.status || 500).json({
    success: false,
    message: err.message || 'Internal Server Error',
    ...(process.env.NODE_ENV === 'development' && { error: err }),
  });
});

// 404 handler
app.use((req: Request, res: Response) => {
  res.status(404).json({ success: false, message: 'Route not found' });
});

// Start server
const PORT = process.env.PORT || 3001;
app.listen(PORT, () => {
  console.log(`✅ Server running on http://localhost:${PORT}`);
  console.log(`📚 API Documentation: http://localhost:${PORT}/api/docs`);
});

// Graceful shutdown
process.on('SIGTERM', async () => {
  await prisma.$disconnect();
  process.exit(0);
});
```

### 2.3 routes/courses.ts

```typescript
import express, { Router, Request, Response } from 'express';
import { PrismaClient } from '@prisma/client';
import { authenticate } from '../middleware/auth';
import { validateCourse } from '../middleware/validation';

const router = Router();
const prisma = new PrismaClient();

// GET all courses for user
router.get('/', authenticate, async (req: Request, res: Response) => {
  try {
    const userId = req.user?.id;
    const courses = await prisma.course.findMany({
      where: { userId },
      include: {
        cpl: true,
        cpmk: true,
        references: true,
      },
      orderBy: { createdAt: 'desc' },
    });
    res.json({ success: true, data: courses });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// GET single course
router.get('/:id', authenticate, async (req: Request, res: Response) => {
  try {
    const { id } = req.params;
    const course = await prisma.course.findUnique({
      where: { id },
      include: {
        cpl: true,
        cpmk: { include: { subCPMK: true } },
        references: true,
        rps: true,
        modules: true,
        worksheets: true,
        assessments: { include: { questions: true } },
        rubrics: { include: { criteria: { include: { levels: true } } } },
      },
    });

    if (!course) {
      return res.status(404).json({ success: false, message: 'Course not found' });
    }

    res.json({ success: true, data: course });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// CREATE course
router.post('/', authenticate, validateCourse, async (req: Request, res: Response) => {
  try {
    const userId = req.user?.id;
    const courseData = req.body;

    const course = await prisma.course.create({
      data: {
        userId,
        ...courseData,
        status: 'draft',
      },
    });

    res.status(201).json({ success: true, data: course });
  } catch (error: any) {
    res.status(400).json({ success: false, message: error.message });
  }
});

// UPDATE course
router.put('/:id', authenticate, validateCourse, async (req: Request, res: Response) => {
  try {
    const { id } = req.params;
    const courseData = req.body;

    const course = await prisma.course.update({
      where: { id },
      data: courseData,
    });

    res.json({ success: true, data: course });
  } catch (error: any) {
    res.status(400).json({ success: false, message: error.message });
  }
});

// DELETE course
router.delete('/:id', authenticate, async (req: Request, res: Response) => {
  try {
    const { id } = req.params;

    await prisma.course.delete({
      where: { id },
    });

    res.json({ success: true, message: 'Course deleted' });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// PUBLISH course
router.post('/:id/publish', authenticate, async (req: Request, res: Response) => {
  try {
    const { id } = req.params;

    const course = await prisma.course.update({
      where: { id },
      data: { status: 'published' },
    });

    res.json({ success: true, data: course });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

export default router;
```

### 2.4 routes/generate.ts

```typescript
import express, { Router, Request, Response } from 'express';
import { authenticate } from '../middleware/auth';
import { generateComparison } from '../controllers/aiController';
import { generateRPS } from '../controllers/aiController';
import { generateModules } from '../controllers/aiController';
import { generateAssessments } from '../controllers/aiController';
import { generateRubrics } from '../controllers/aiController';

const router = Router();

// Generate curriculum comparison
router.post('/comparison', authenticate, async (req: Request, res: Response) => {
  try {
    const { courseId } = req.body;
    const result = await generateComparison(courseId);
    res.json({ success: true, data: result });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// Generate RPS
router.post('/rps', authenticate, async (req: Request, res: Response) => {
  try {
    const { courseId } = req.body;
    const result = await generateRPS(courseId);
    res.json({ success: true, data: result });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// Generate Modules
router.post('/modules', authenticate, async (req: Request, res: Response) => {
  try {
    const { courseId } = req.body;
    const result = await generateModules(courseId);
    res.json({ success: true, data: result });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// Generate Assessments
router.post('/assessments', authenticate, async (req: Request, res: Response) => {
  try {
    const { courseId } = req.body;
    const result = await generateAssessments(courseId);
    res.json({ success: true, data: result });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// Generate Rubrics
router.post('/rubrics', authenticate, async (req: Request, res: Response) => {
  try {
    const { courseId } = req.body;
    const result = await generateRubrics(courseId);
    res.json({ success: true, data: result });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

// Generate all (complete package)
router.post('/all', authenticate, async (req: Request, res: Response) => {
  try {
    const { courseId } = req.body;
    
    // Generate semua output secara berurutan
    const comparison = await generateComparison(courseId);
    const rps = await generateRPS(courseId);
    const modules = await generateModules(courseId);
    const assessments = await generateAssessments(courseId);
    const rubrics = await generateRubrics(courseId);

    res.json({
      success: true,
      data: {
        comparison,
        rps,
        modules,
        assessments,
        rubrics,
      },
    });
  } catch (error: any) {
    res.status(500).json({ success: false, message: error.message });
  }
});

export default router;
```

### 2.5 controllers/aiController.ts

```typescript
import { OpenAI } from 'openai';
import { PrismaClient } from '@prisma/client';
import { prompts } from '../lib/aiPrompts';

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

const prisma = new PrismaClient();

export async function generateComparison(courseId: string) {
  try {
    const course = await prisma.course.findUnique({
      where: { id: courseId },
      include: { cpl: true, cpmk: true },
    });

    if (!course) throw new Error('Course not found');

    const prompt = prompts.comparison(course);

    const message = await openai.chat.completions.create({
      model: 'gpt-4-turbo-preview',
      messages: [
        {
          role: 'user',
          content: prompt,
        },
      ],
      temperature: 0.7,
      max_tokens: 4000,
    });

    const content = message.choices[0].message.content || '';
    return JSON.parse(content);
  } catch (error
```
