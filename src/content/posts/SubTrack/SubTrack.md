---
title: SubTrack – Subscription Tracker App
published: 2026-03-13
description: "A Flutter mobile app for tracking recurring subscriptions, with a payment calendar, reminders and Supabase sync."
image: ""
tags: ["Mobile", "Flutter", "Dart", "Supabase", "Riverpod"]
category: Projects
draft: false
---

## 🎯 Project Overview

**SubTrack** is a mobile app that helps users keep track of their subscriptions and other recurring payments — so they never miss a due date or get charged by surprise. It was built as a team project for the Mobile Application Development course.

::github{repo="SCKagura/SubTrack"}

---

## 🔧 Tech Stack

| **Component**        | **Technologies**                              |
|----------------------|-----------------------------------------------|
| Frontend             | Flutter (Dart)                                |
| State Management     | Riverpod                                      |
| Backend & Database   | Supabase (PostgreSQL, Auth, Realtime)         |
| Architecture         | Clean Architecture                            |
| Libraries            | table_calendar, fl_chart, flutter_local_notifications |

---

## ✨ Key Features

- **🗓️ Interactive Calendar** — markers show every payment due date in the month.
- **🔔 Smart Notifications** — local reminders before each payment is due.
- **📊 Payment History** — review past payments, each linked to its real billing cycle.
- **🔐 Google Sign-In** — secure login with Google OAuth, data synced through Supabase.
- **📂 Dynamic Categories** — add, edit or remove expense categories, updated on screen in real time.
- **✨ Polished UI** — gradients and shadows for a smooth, modern feel.

---

## 👥 Team

| Name                     | Student ID |
|--------------------------|------------|
| Boonyawut Buthboon       | 650612088  |
| Athitaya Thiang-arom     | 650612108  |

---

## 📚 What I Learned

- Building a cross-platform app with Flutter and Riverpod
- Using Supabase as a backend (auth, Postgres, realtime streams)
- Scheduling local notifications across time zones
