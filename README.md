# MorphField Frontend

*Live:* https://www.morphfield.co

Built for a real client. MorphField is a human and systemic development consultancy. This is the Angular front end of its website, presenting programs, projects, social practice and media, and letting visitors connect or manage an account.

## My role
I built the Angular front end. The .NET backend was built by a teammate. The source code is private.

## Features

### Public website
- *Home:* introduction, featured programs, insights, upcoming events and contact calls to action.
- *About MorphField:* the organization and its approach.
- *Individual programs:* overview and detail pages for the SINAI Leadership Program and MorphField Personal Coaching, including a SINAI application form.
- *Corporate projects:* overview and detail pages for The Delta Project and EcoLearn, including an EcoLearn enquiry form.
- *Social Practice:* practice overview and an explore-possibilities page.
- *Contact:* an enquiry form with categorized interests.
- *Media:* MorphField Journal articles and Radio Nawa audio content.
- *Responsive navigation and layouts* for the public website and account pages.

### Account pages
- Sign in and registration.
- Forgot-password flow with email verification code, resend cooldown and password reset.
- Form validation, password visibility controls, loading states and user-facing error messages.

## Tech stack
- *Angular 21* and TypeScript for the app, routing and components
- *Tailwind CSS 4* for layout and styling
- *Custom SCSS/CSS design system* for colors, typography, responsive layouts and reusable visual patterns
- *Custom UI components* such as magic-card, shimmer-button, aurora surfaces and image reveal effects
- *Font Awesome Free for icons
- *Typography:* Lato, with Cormorant Garamond, DM Sans and Lora via Fontsource
- *Backend (built by a teammate):* .NET

## Main routes

| Page | Route |
| --- | --- |
| Home | /home |
| About | /about-us |
| Individual programs | /individual-programs |
| SINAI Leadership | /individual-programs/sinai-leadership |
| Personal coaching | /individual-programs/morphfield-coaching |
| Corporate projects | /corporate-projects |
| The Delta Project | /corporate-projects/delta-project |
| EcoLearn | /corporate-projects/ecolearn |
| Social Practice | /social-practice |
| Contact | /contact-us |
| Media | /media |
| Journal | /journal |
| Radio Nawa | /media/listen |
| Sign in / Register / Forgot password | /login, /register, /forgot-password |

## Project structure
text
src/app/
├── core/       # Services, guards, interceptors and types
├── features/   # Public website and account features
├── layouts/    # Public and account page layouts
├── shared/     # Reusable components, services and types
└── utilities/  # Shared utility code


## Author
Ahmed Ali Mansy, Front-End Developer
LinkedIn: https://www.linkedin.com/in/ahmed-ali-753961209
