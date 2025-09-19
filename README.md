# Product Data Explorer

A full-stack web application to explore products from [World of Books](https://www.worldofbooks.com/), built as part of an assignment.

Users can navigate from high-level **navigation headings → categories → products → product detail pages** powered by **live, on-demand scraping**.

---

## Tech Stack

### Frontend
- Next.js (App Router)
- TypeScript
- Tailwind CSS
- SWR (for data fetching)
- Responsive & accessible (WCAG AA basics)

### Backend
- NestJS (Node.js + TypeScript)
- Prisma ORM
- PostgreSQL database
- Crawlee + Playwright for live scraping
- RESTful API endpoints

---

## Features

✅ Landing page that loads navigation headings  
✅ Category drilldown pages  
✅ Product grid with pagination  
✅ Product detail pages with metadata, ratings, and reviews  
✅ Client-side browsing history persistence  
✅ On-demand scraping with caching and deduplication  
✅ Proper DTO validation, error handling, logging  
✅ Basic rate limiting and concurrency handling  
✅ Responsive and accessible design  

---

## Suggested Database Schema

```prisma
model Navigation {
  id            String   @id @default(uuid())
  title         String   @unique
  slug          String   @unique
  lastScrapedAt DateTime @default(now())
}

model Category {
  id            String   @id @default(uuid())
  navigationId  String
  parentId      String?
  title         String
  slug          String
  productCount  Int?
  lastScrapedAt DateTime @default(now())
}

model Product {
  id            String   @id @default(uuid())
  sourceId      String   @unique
  title         String
  price         Float
  currency      String
  imageUrl      String
  sourceUrl     String   @unique
  lastScrapedAt DateTime @default(now())
}

model ProductDetail {
  productId     String   @id
  description   String?
  specs         Json?
  ratingsAvg    Float?
  reviewsCount  Int?
}

model Review {
  id         String   @id @default(uuid())
  productId  String
  author     String?
  rating     Int?
  text       String?
  createdAt  DateTime @default(now())
}

model ViewHistory {
  id         String   @id @default(uuid())
  sessionId  String
  pathJson   Json
  createdAt  DateTime @default(now())
}
