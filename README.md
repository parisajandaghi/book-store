# LOGOS Book Store

### A Full-Stack Online Bookstore

A bilingual (English / Persian) bookstore application built with
Next.js, TypeScript, Mantine UI, and SQLite.

[![Live
Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Website-2ea44f?style=for-the-badge)](https://logos-bookstore.chbkn.dev)
[![GitHub](https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github)](https://github.com/parisajandaghi/book-store)

**Developer: [Parisa Jandaghi](https://github.com/parisajandaghi)**
:::

---

## Table of Contents

- [English](#english)
  - [Overview](#overview)
  - [Screenshots](#screenshots)
  - [Features](#features)
  - [Tech Stack](#tech-stack)
  - [Project Structure](#project-structure)
  - [Getting Started](#getting-started)
  - [Available Scripts](#available-scripts)
  - [Deployment](#deployment)
- [فارسی](#فارسی)
  - [معرفی پروژه](#معرفی-پروژه)
  - [تصاویر پروژه](#تصاویر-پروژه)
  - [امکانات](#امکانات)
  - [تکنولوژی‌ها](#تکنولوژیها)
  - [ساختار پروژه](#ساختار-پروژه)
  - [راه‌اندازی پروژه](#راهاندازی-پروژه)
  - [اسکریپت‌ها](#اسکریپتها)
  - [انتشار پروژه](#انتشار-پروژه)
- [Author](#author)

---

# English

## Overview

**LOGOS Book Store** is a full-stack online bookstore built to provide
users with a convenient way to discover books, search the catalog, view
book details, manage a shopping cart, and place orders.

The application includes user-facing shopping flows as well as
administrative features for managing the store. It supports both Persian
and English, with a responsive interface for different screen sizes.

🔗 **Live application:**
[logos-bookstore.chbkn.dev](https://logos-bookstore.chbkn.dev)

## Screenshots

Add your screenshots to `public/screenshots/` in the repository, using
the filenames below. The images will then appear in this section.

---

Homepage Book Catalog

---

![Homepage](public/screenshots/homepage.png) ![Book
                                                 catalog](public/screenshots/books.png)

---

---

Book Details Shopping Cart

---

![Book                                          ![Shopping
  details](public/screenshots/book-details.png)   cart](public/screenshots/cart.png)

---

Admin Dashboard

---

![Admin dashboard](public/screenshots/admin-dashboard.png)

> **Tip:** If your screenshot filenames are different, update the image
> paths in this section to match your actual files.

## Features

### Storefront

- Book catalog and book details pages
- Book search with autocomplete
- Keyboard navigation for search suggestions
- Shopping cart and quantity management
- Checkout and order placement
- Order history
- Responsive layout
- Persian and English language support

### User Account

- User registration and login
- Authentication and session handling
- Password recovery flow
- User profile and address management

### Administration

- Admin dashboard
- Book management
- User management
- Order management
- Store settings
- Administrative statistics and charts

## Tech Stack

---

Technology Purpose

---

[Next.js 16](https://nextjs.org/) React framework, App Router, and
API routes

[React 19](https://react.dev/) UI library

[TypeScript](https://www.typescriptlang.org/) Static typing

[Mantine UI 8](https://mantine.dev/) UI components, hooks, forms, and
notifications

[SQLite](https://www.sqlite.org/) Database

[Jotai](https://jotai.org/) Client-side state management

[next-intl](https://next-intl.dev/) Internationalization

[Axios](https://axios-http.com/) HTTP requests

[SWR](https://swr.vercel.app/) Data fetching and caching

[jose](https://github.com/panva/jose) JWT-related operations

[Argon2](https://github.com/ranisalt/node-argon2) Password hashing

[Nodemailer](https://nodemailer.com/) Email delivery

[Recharts](https://recharts.org/) Charts and data visualization

[Day.js](https://day.js.org/) Date utilities

---

## Project Structure

The application is organized by routes, shared components, features,
services, and utilities.

```text
src/
├── app/
│   ├── [locale]/       # Localized application routes
│   └── api/            # API route handlers
├── components/         # Shared UI and layout components
├── features/           # Feature-oriented modules
├── lib/                # Database and initialization logic
├── services/           # Business logic and data access
├── store/              # Global state
├── styles/             # Global styles and theme
├── types/              # Shared TypeScript types
└── utils/              # Utility functions

messages/               # Translation messages
public/                 # Static assets
data/                   # Application data
```

## Getting Started

### Prerequisites

- Node.js version compatible with the installed Next.js release
- npm
- The environment configuration required by the application

### 1. Clone the repository

```bash
git clone https://github.com/parisajandaghi/book-store.git
cd book-store
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create your local environment file and provide the configuration
required by the application, such as authentication secrets and
email/SMTP settings.

Do not commit `.env` files, credentials, database files containing real
user data, or other secrets to the repository.

### 4. Run the development server

```bash
npm run dev
```

Open <http://localhost:3000> in your browser.

## Available Scripts

Command Description

---

`npm run dev` Starts the development server
`npm run build` Creates a production build
`npm run start` Starts the production server
`npm run lint` Runs ESLint

## Deployment

The application is deployed on **Chabokan**.

🔗 **Production URL:** <https://logos-bookstore.chbkn.dev>

If you deploy another instance, make sure the runtime environment has
the required environment variables and a persistent, writable location
for the SQLite database.

---

# فارسی

## معرفی پروژه

**LOGOS Book Store** یک فروشگاه آنلاین کتاب است که با هدف فراهم کردن
تجربه‌ای ساده و کاربردی برای جستجو، مشاهده و خرید کتاب توسعه داده شده
است.

کاربران می‌توانند در میان کتاب‌ها جستجو کنند، جزئیات هر کتاب را ببینند،
محصولات موردنظرشان را به سبد خرید اضافه کنند و سفارش خود را ثبت کنند.
پروژه علاوه بر بخش فروشگاه، امکانات مدیریتی برای مدیریت کتاب‌ها، کاربران
و سفارش‌ها نیز دارد.

این برنامه از دو زبان فارسی و انگلیسی پشتیبانی می‌کند و رابط کاربری آن
برای اندازه‌های مختلف صفحه نمایش طراحی شده است.

🔗 **مشاهده نسخه آنلاین:**
[logos-bookstore.chbkn.dev](https://logos-bookstore.chbkn.dev)

## تصاویر پروژه



---

صفحه اصلی فهرست کتاب‌ها

---

![صفحه                                   ![فهرست
  اصلی](public/screenshots/homepage.png)   کتاب‌ها](public/screenshots/books.png)

---

---

جزئیات کتاب سبد خرید

---

![جزئیات                                     ![سبد
  کتاب](public/screenshots/book-details.png)   خرید](public/screenshots/cart.png)

---

پنل مدیریت

---

![پنل مدیریت](public/screenshots/admin-dashboard.png)



## امکانات

### بخش فروشگاه

- نمایش فهرست کتاب‌ها و صفحه جزئیات هر کتاب
- جستجوی کتاب همراه با پیشنهاد خودکار
- امکان پیمایش پیشنهادهای جستجو با صفحه‌کلید
- سبد خرید و مدیریت تعداد محصولات
- فرایند ثبت سفارش
- مشاهده تاریخچه سفارش‌ها
- طراحی واکنش‌گرا (Responsive)
- پشتیبانی از زبان فارسی و انگلیسی

### حساب کاربری

- ثبت‌نام و ورود کاربران
- احراز هویت و مدیریت نشست کاربر
- فرایند بازیابی رمز عبور
- مدیریت پروفایل و آدرس‌های کاربر

### پنل مدیریت

- داشبورد مدیریتی
- مدیریت کتاب‌ها
- مدیریت کاربران
- مدیریت سفارش‌ها
- تنظیمات فروشگاه
- نمایش آمار و نمودارهای مدیریتی

## تکنولوژی‌های استفاده‌شده

تکنولوژی کاربرد

---

Next.js 16 فریم‌ورک اصلی، App Router و API Routes
React 19 توسعه رابط کاربری
TypeScript تایپ‌گذاری ایستا
Mantine UI 8 کامپوننت‌ها، هوک‌ها، فرم‌ها و اعلان‌ها
SQLite پایگاه داده
Jotai مدیریت وضعیت سمت کاربر
next-intl چندزبانه‌سازی
Axios ارسال درخواست‌های HTTP
SWR دریافت و کش کردن داده‌ها
jose عملیات مرتبط با JWT
Argon2 هش کردن رمز عبور
Nodemailer ارسال ایمیل
Recharts نمایش نمودار و داده‌ها
Day.js مدیریت تاریخ

## ساختار پروژه

ساختار پروژه به بخش‌های مسیرها، کامپوننت‌های مشترک، ماژول‌های ویژگی‌ها،
سرویس‌ها و ابزارهای کمکی تقسیم شده است.

```text
src/
├── app/
│   ├── [locale]/       # مسیرهای چندزبانه برنامه
│   └── api/            # مدیریت API Routes
├── components/         # کامپوننت‌های مشترک رابط کاربری
├── features/           # ماژول‌های مبتنی بر قابلیت
├── lib/                # دیتابیس و منطق راه‌اندازی
├── services/           # منطق تجاری و دسترسی به داده‌ها
├── store/              # مدیریت وضعیت سراسری
├── styles/             # استایل‌های عمومی و تم
├── types/              # تایپ‌های مشترک TypeScript
└── utils/              # توابع کمکی

messages/               # فایل‌های ترجمه
public/                 # فایل‌های استاتیک
data/                   # داده‌های برنامه
```

## راه‌اندازی پروژه

### پیش‌نیازها

- نسخه‌ای از Node.js که با نسخه Next.js پروژه سازگار باشد
- npm
- تنظیم متغیرهای محیطی موردنیاز برنامه

### ۱. دریافت پروژه

```bash
git clone https://github.com/parisajandaghi/book-store.git
cd book-store
```

### ۲. نصب وابستگی‌ها

```bash
npm install
```

### ۳. تنظیم متغیرهای محیطی

یک فایل محیطی محلی ایجاد کنید و تنظیمات موردنیاز برنامه، مانند کلیدهای
احراز هویت و اطلاعات ایمیل یا SMTP را در آن قرار دهید.

فایل‌های `.env`، اطلاعات محرمانه، فایل دیتابیس حاوی اطلاعات واقعی کاربران
و سایر داده‌های حساس را در GitHub منتشر نکنید.

### ۴. اجرای پروژه در محیط توسعه

```bash
npm run dev
```

سپس آدرس زیر را در مرورگر باز کنید:

<http://localhost:3000>

## اسکریپت‌های قابل اجرا

دستور توضیحات

---

`npm run dev` اجرای سرور توسعه
`npm run build` ساخت نسخه Production
`npm run start` اجرای نسخه Production
`npm run lint` اجرای ESLint

## انتشار پروژه

این پروژه روی زیرساخت **چابکان (Chabokan)** منتشر شده است.

🔗 **آدرس نسخه آنلاین:** <https://logos-bookstore.chbkn.dev>

برای انتشار نمونه دیگری از پروژه، متغیرهای محیطی موردنیاز و مسیر دائمی و
قابل نوشتن برای دیتابیس SQLite را در محیط اجرا تنظیم کنید.

---

## Author

**Parisa Jandaghi**

- GitHub: [@parisajandaghi](https://github.com/parisajandaghi)
- Project Repository:
  [book-store](https://github.com/parisajandaghi/book-store)
- Live Demo: [LOGOS Book Store](https://logos-bookstore.chbkn.dev)

---


**Built with care by Parisa Jandaghi**

