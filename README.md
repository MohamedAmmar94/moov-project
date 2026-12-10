# MOOV — AI-Powered Personal Growth & Wellness Platform

<p align="center">
  <strong>A personalized journey toward better habits, self-awareness, and continuous personal growth.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white" alt="PHP 8.1+" />
  <img src="https://img.shields.io/badge/Laravel-10-FF2D20?logo=laravel&logoColor=white" alt="Laravel 10" />
  <img src="https://img.shields.io/badge/AI-Gemini%20%7C%20OpenAI-8E75B2" alt="Gemini and OpenAI" />
  <img src="https://img.shields.io/badge/API-REST-0A7EA4" alt="REST API" />
  <img src="https://img.shields.io/badge/Status-Production-success" alt="Production" />
</p>

---

## Project Overview

**MOOV** (طوّر نفسك) is a personal growth and wellness platform designed to help users understand themselves, discover meaningful goals, and build better daily habits.

The platform combines a rich digital content library, personalized learning journeys, AI-powered recommendations, an intelligent conversational assistant, assessments, coaching services, and gamification.

Its recommendation experience connects user goals with relevant content, helping users discover resources that match their interests and personal development needs.

## Key Platform Features

### 1. Personalized Content Library
- Books and book summaries.
- Articles and educational content.
- Audiobooks and podcasts.
- Videos and meditation content.
- Free and premium content experiences.
- Content discovery through categories and recommendations.

### 2. AI-Powered Recommendations

MOOV uses a hybrid recommendation workflow to identify content relevant to users' goals.

1. Generate embeddings for goals and content using Gemini.
2. Retrieve semantically relevant candidate content through vector search.
3. Evaluate the relationship between each goal and retrieved content using Gemini or OpenAI.
4. Produce a relevance score from 0 to 100 for each evaluated goal-content pair.
5. Rank and recommend relevant content.

This combines semantic retrieval with AI-based relevance evaluation.

### 3. AI Personal Assistant
- Explore personal challenges and questions.
- Identify relevant goals.
- Discover related platform content.
- Receive contextual recommendations and guidance.

### 4. Goals, Assessments & Personal Journeys
- Goal discovery through assessments.
- Personalized development journeys.
- Structured stages and activities.
- Daily tasks based on user goals.
- Progress tracking through daily activities.

### 5. Coaching & Programs
- Browse development programs.
- Book coaching consultations.
- Access structured personal development experiences.

### 6. Gamification & Rewards
- Earn points through platform activities.
- Reward daily engagement and task completion.
- Encourage consistent usage through login streaks.
- Redeem points for eligible content, programs, and platform rewards.

### 7. Subscriptions & Payments
- Google Play subscriptions.
- Apple App Store subscriptions.
- Stripe payment workflows.
- Free and premium content access.

### 8. Admin & Content Management
- Content and category management.
- Goals, programs, and journeys.
- User and subscription management.
- Reports and operational workflows.
- Roles and permissions.

---

## AI Recommendation Architecture

The recommendation engine follows a hybrid semantic-search and LLM-evaluation approach.

```mermaid
flowchart TD
    A[User Goals] --> B[Generate Embeddings]
    C[Platform Content] --> D[Generate Content Embeddings]
    B --> E[Vector Search]
    D --> E
    E --> F[Retrieve Candidate Content]
    A --> G[AI Relevance Evaluation]
    F --> G
    G --> H[Gemini / OpenAI]
    H --> I[Relevance Score 0–100]
    I --> J[Ranked Recommendations]
    J --> K[Personalized User Experience]
```

The vector-search stage narrows down the candidate content. The AI evaluation stage then assesses how relevant each retrieved item is to the user's goals.

---

## Backend Engineering Contributions

My work focused on backend development, integrations, platform workflows, and production operations.

### Backend & API Development
- Developed backend features using Laravel and PHP.
- Designed and maintained RESTful APIs.
- Implemented modular business functionality across the platform.
- Worked with authentication, authorization, and role-based access.
- Applied the Repository Pattern in relevant application areas.

### AI Integrations
- Integrated Gemini and OpenAI capabilities.
- Implemented AI-powered conversational experiences.
- Worked on embedding generation and vector-based content retrieval.
- Developed goal-to-content relevance evaluation workflows.

### Payments & Subscriptions
- Integrated Stripe payment workflows.
- Worked with Google Play and Apple App Store subscription flows.
- Implemented subscription-related business logic and access management.

### Background Processing & Notifications
- Implemented Laravel Queue Jobs for background processing.
- Worked on scheduled tasks and daily notifications.
- Implemented user-engagement notification workflows.
- Integrated Firebase notifications and email services.

### Performance & Infrastructure
- Used Redis caching to support application performance.
- Worked with Linux server environments.
- Configured and managed Nginx and SSL.
- Worked on production deployment and application operations.

### Quality & Testing
- Implemented Unit and Feature Tests using PHPUnit.
- Worked on API reliability and backend performance.
- Focused on maintainable business logic and application structure.

---
## Key Technical Challenges & Solutions

### 1. Building Relevant AI-Powered Recommendations

**Challenge:**  
Matching users' personal goals with relevant content across a large and diverse library of books, articles, audiobooks, videos, meditations, and podcasts.

**Solution:**  
Designed a hybrid AI recommendation pipeline:
- Generated embeddings using Gemini to represent goals and content semantically.
- Used vector search to retrieve relevant candidate content.
- Applied LLM-based evaluation using Gemini and OpenAI to assess each goal-content pair and generate a relevance score (0–100).
- Ranked the results to provide personalized content recommendations.

### 2. Integrating Multiple Subscription Providers

**Challenge:**  
Supporting subscriptions and payments across different platforms, including web and mobile applications.

**Solution:**  
Integrated multiple payment providers:
- Stripe for web payments.
- Google Play for Android subscriptions.
- Apple App Store for iOS subscriptions.

This enabled users to access premium content and services through their preferred platform.

### 3. Automating Background Processes

**Challenge:**  
Handling recurring tasks and user engagement activities without slowing down the main application experience.

**Solution:**  
Leveraged Laravel Queues and scheduled jobs to handle background operations, including:
- Daily tasks and notifications.
- Scheduled content-related operations.
- User engagement reminders for inactive users.
- Automated notification delivery.

### 4. Improving Application Performance

**Challenge:**  
Maintaining a responsive experience while handling multiple content modules, user interactions, and API requests.

**Solution:**  
Used Redis caching and backend optimization techniques to improve response times and reduce unnecessary processing.

### 5. Ensuring Backend Reliability

**Challenge:**  
Maintaining application stability as business features and backend complexity increased.

**Solution:**  
Implemented automated Unit and Feature Tests to validate business logic, API behavior, and critical application workflows.

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | PHP 8.1+, Laravel 10 |
| API | Laravel Sanctum, REST APIs |
| AI | Google Gemini, OpenAI |
| Recommendation | Embeddings, Vector Search, LLM Evaluation |
| Payments | Stripe, Google Play, Apple App Store |
| Cache & Queues | Redis, Laravel Queues |
| Notifications | Firebase Cloud Messaging, Email |
| Admin UI | Laravel Blade, Quickadimnpanel |
| Media | Spatie Media Library |
| Exports | Laravel Excel |
| Testing | PHPUnit |
| Infrastructure | Linux, Nginx, SSL |

---

## Application Showcase

The images below are presentation-ready versions of the original application screenshots. Original screenshots are also included in `assets/screenshots/`.

### Showcase Overview

<p align="center">
  <img src="assets/showcase/moov-showcase-01.jpg" alt="MOOV application showcase — home, discovery and journeys" width="100%" />
</p>

<p align="center">
  <img src="assets/showcase/moov-showcase-02.jpg" alt="MOOV application showcase — AI assistant and rewards" width="100%" />
</p>

### Individual Screens

| Experience | Preview |
|---|---|
| Home Dashboard | ![Home Dashboard](assets/showcase/home-dashboard.png) |
| Daily Tips & Coaching | ![Daily Tips and Coaching](assets/showcase/daily-tips-coaching.png) |
| Content Discovery | ![Content Discovery](assets/showcase/content-discovery.png) |
| Mood Assessment | ![Mood Assessment](assets/showcase/mood-assessment.png) |
| Personal Journeys | ![Personal Journeys](assets/showcase/personal-journeys.png) |
| Daily Tasks | ![Daily Tasks](assets/showcase/daily-tasks.png) |
| AI Personal Assistant | ![AI Personal Assistant](assets/showcase/ai-assistant-chat.png) |
| AI Recommendations | ![AI Recommendations](assets/showcase/ai-assistant-recommendations.png) |
| Rewards & Points | ![Rewards and Points](assets/showcase/rewards-points.png) |
| Redeem Rewards | ![Redeem Rewards](assets/showcase/redeem-rewards.png) |

---

## Demo

**Project Demo:** [Watch MOOV Demo](https://drive.google.com/file/d/1eBg8ruVFUmx9FwJde3s35TgLLTH8_IG8/view?usp=drive_link)

---

## Project Information

- **Project:** MOOV (طوّر نفسك)
- **Type:** Personal Growth & Wellness Platform
- **Backend:** Laravel 10 / PHP
- **Project Status:** Production
- **Repository:** Documentation and visual assets only.

> **Note:** The application source code is private and is not included in this repository. Screenshots and demo materials are provided for portfolio and project presentation purposes.
