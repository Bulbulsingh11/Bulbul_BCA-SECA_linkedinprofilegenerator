# AI LinkedIn Profile Generator (ProfileAI)

**A web app that helps students and professionals draft a stronger LinkedIn profile, with a guided profile builder, a career coach and profile optimization tips.**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-6-CA4245?logo=reactrouter&logoColor=white)

## About

A well-written LinkedIn profile matters for internships, jobs and networking, but many people struggle to write a compelling headline and summary or to structure their experience. ProfileAI walks the user through a short form (role, industry, experience, skills, education and preferred tone) and turns it into a structured, ready-to-edit LinkedIn profile draft. Built-in assistants add career guidance and profile optimization tips.

This was built as a BCA team project at KR Mangalam University. The project synopsis is included in the repo: [`Synopsis Report[1].pdf`](<Synopsis Report[1].pdf>).

> **Current status:** this is a front-end prototype. Profile generation, Career Coach answers and the contact form are simulated in the browser with templates and predefined responses. No AI model or backend is connected yet.

## Features

- 📝 **Profile Generator**: a 3-step wizard (basic information, then professional details, then the generated profile) that builds a structured profile with About, Experience, Skills and Education sections
- 🎚️ **Tone selection**: Professional, Conversational, Dynamic or Technical
- 💬 **Career Coach**: floating chat widget with topics (Career Growth, Skills & Expertise, Career Goals) and typed-out guidance
- ✨ **Profile Advisor**: floating widget with tips for headlines, summaries, projects and more
- 🏠 **Marketing site**: landing page (hero, features, testimonials, call to action), About and Contact pages, and a 404 page
- 📊 **Dashboard layout** with sidebar navigation
- 📱 Fully responsive design with a modern UI built with Tailwind CSS

## Tech Stack

- React 18 + TypeScript
- Vite
- Tailwind CSS
- React Router v6
- Lucide React icons
- ESLint + typescript-eslint

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Install and run

```bash
git clone https://github.com/Bulbulsingh11/Bulbul_BCA-SECA_linkedinprofilegenerator.git
cd Bulbul_BCA-SECA_linkedinprofilegenerator
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser. The generator is at `/dashboard`.

No environment variables are required.

### Other scripts

```bash
npm run build     # production build into dist/
npm run preview   # preview the production build
npm run lint      # run ESLint
```

## Project Structure

```
├── index.html
├── Synopsis Report[1].pdf    # Project synopsis
├── src/
│   ├── App.tsx               # Routes: /, /about, /contact, /dashboard, 404
│   ├── main.tsx              # Application entry point
│   ├── components/
│   │   ├── dashboard/        # ProfileGenerator, CareerCoach, ProfileAdvisor
│   │   ├── home/             # Hero, Features, Testimonials, CTA
│   │   ├── layouts/          # Main and dashboard layouts, header, footer
│   │   └── ui/               # Button, ContactForm
│   └── pages/                # Home, About, Contact, Dashboard, NotFound
├── tailwind.config.js
└── vite.config.ts
```

## Roadmap

- Connect the generator to a real language model API (the NLP-based approach described in the synopsis)
- Make the Download button export the generated profile
- Add the `/dashboard/profiles` and `/dashboard/settings` pages linked from the sidebar

## Team

- **Bulbul Singh**: Full Stack Developer ([github.com/Bulbulsingh11](https://github.com/Bulbulsingh11))
- **Sam Murthy**: Developer
- **Sanskar Gupta**: UI/UX Designer

Supervised by Dr. Tanvi, School of Engineering and Technology, KR Mangalam University.

## License

No open-source license has been chosen yet. This is a team project, so the team members will decide on the license together.

## Author

Maintained by **Bulbul Singh**: [github.com/Bulbulsingh11](https://github.com/Bulbulsingh11)
