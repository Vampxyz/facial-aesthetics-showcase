# 🌸 Facial Aesthetics Management System

![Status](https://img.shields.io/badge/STATUS-IN_DEVELOPMENT-orange)
![License](https://img.shields.io/badge/LICENSE-PROPRIETARY-red)

> A robust Full-stack solution to modernize aesthetics clinic operations, automating scheduling, loyalty management, and financial oversight.

---

## 📸 Overview

This system solves manual management issues and scheduling conflicts through a modern web platform. It provides distinct, secure interfaces for **Clients** (booking and history) and **Professionals** (schedule management and service execution).

### 🖥️ Dashboard & Booking

![Dashboard Preview](/assets/Image_260213.png)
_Main dashboard featuring booking summary and quick navigation._

### 📅 Smart Professional Schedule

![Schedule Preview](/assets/Image_260212.png)
_Professional daily view with date navigation and real-time conflict checking._

---

## 🚀 Key Features

### 🔒 Authentication & Security (RBAC)

- Secure login system powered by **Supabase Auth**.
- **Role-Based Access Control (RBAC):**
  - **Client:** View personal data and book appointments.
  - **Professional:** Access to the full schedule and management tools.
  - **Admin/Owner:** Full system control.

### 📅 Smart Scheduling

- **Server-Side Validation:** The system checks the database in real-time for availability before confirming any booking.
- **Overbooking Prevention:** Automatic blocking of already booked time slots.
- **Optimized UX:** Interactive dropdowns and calendars for date/time selection.

### ⭐ Automated Loyalty System

- Logic implemented via **PostgreSQL Database Functions (RPC)**.
- Upon completing an appointment, the system atomically and securely increments the client's loyalty score.

### 🛠️ Full Management (CRUD)

- **Appointments:** Create, Read, Update, and Cancel bookings.
- **Quick Actions:** Professionals can complete or cancel appointments directly from the schedule card using a context menu.

---

## 🛠️ Tech Stack

Built using the most modern ecosystem in React/Next.js:

- **Frontend:**
  - [Next.js 15 (App Router)](https://nextjs.org/) - Hybrid React Framework.
  - [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework.
  - [Shadcn/ui](https://ui.shadcn.com/) - Accessible and reusable UI components.
  - [Lucide React](https://lucide.dev/) - Lightweight icons.
  - [Date-fns](https://date-fns.org/) - Robust date and timezone manipulation.

- **Backend & Data:**
  - **Server Actions:** Backend logic executed directly on the Next.js server.
  - **Supabase:** Backend-as-a-Service (PostgreSQL, Auth, Realtime).
  - **Prisma ORM:** Type-safe database access and migrations.
  - **Zod:** Schema validation for forms and API data.

---

## 🧠 Challenges & Learnings

During development, I tackled and solved complex architectural and business logic challenges:

1.  **Data Integrity:** Implemented RPC functions in PostgreSQL to ensure the loyalty system never fails under race conditions.
2.  **Timezone Management:** Strict handling of dates (UTC vs. Local Time) to ensure the schedule displays correctly across different devices.
3.  **Security:** Applied `Security Definer` on database functions to allow restricted operations without exposing critical permissions.

---

## 📂 Project Structure

<details >

<summary>Stucture folder</summary>

```text
    .
    ├── app
    │   ├── admin
    │   │   └── access-control
    │   │       ├── actions.ts
    │   │       └── page.tsx
    │   ├── api
    │   │   └── availability
    │   │       └── route.ts
    │   ├── appointments
    │   │   ├── actions.ts
    │   │   └── page.tsx
    │   ├── booking
    │   │   └── actions.ts
    │   ├── dashboard
    │   │   └── page.tsx
    │   ├── error
    │   │   └── page.tsx
    │   ├── globals.css
    │   ├── layout.tsx
    │   ├── page.tsx
    │   ├── professional
    │   │   ├── schedule
    │   │   │   ├── actions.ts
    │   │   │   └── page.tsx
    │   │   └── settings
    │   ├── profile
    │   │   ├── actions.ts
    │   │   └── page.tsx
    │   ├── signin
    │   │   └── page.tsx
    │   └── signup
    │       └── page.tsx
    ├── components
    │   ├── admin
    │   │   └── usersTable.tsx
    │   ├── appointments
    │   │   ├── appointmentCard.tsx
    │   │   └── updateButton.tsx
    │   ├── booking
    │   │   └── bookingForm.tsx
    │   ├── dashboard
    │   │   ├── appointments.tsx
    │   │   ├── greetings.tsx
    │   │   └── header.tsx
    │   ├── logOut.tsx
    │   ├── professional
    │   │   ├── scheduleAppointmentCard.tsx
    │   │   └── scheduleCalendar.tsx
    │   ├── profile
    │   │   └── profileForm.tsx
    │   ├── settings.tsx
    │   ├── signin
    │   │   └── loginForm.tsx
    │   ├── signup
    │   │   └── signUpForm.tsx
    │   ├── theme
    │   │   ├── theme-provider.tsx
    │   │   └── themeToggle.tsx
    │   ├── ui
    │   │   ├── alert-dialog.tsx
    │   │   ├── alert.tsx
    │   │   ├── avatar.tsx
    │   │   ├── badge.tsx
    │   │   ├── button-group.tsx
    │   │   ├── button.tsx
    │   │   ├── calendar.tsx
    │   │   ├── card.tsx
    │   │   ├── dialog.tsx
    │   │   ├── dropdown-menu.tsx
    │   │   ├── form.tsx
    │   │   ├── input-group.tsx
    │   │   ├── input.tsx
    │   │   ├── item.tsx
    │   │   ├── kbd.tsx
    │   │   ├── label.tsx
    │   │   ├── popover.tsx
    │   │   ├── select.tsx
    │   │   ├── separator.tsx
    │   │   ├── sonner.tsx
    │   │   ├── spinner.tsx
    │   │   ├── switch.tsx
    │   │   ├── table.tsx
    │   │   ├── textarea.tsx
    │   │   └── tooltip.tsx
    │   └── upcomingAppointments.tsx
    ├── components.json
    ├── eslint.config.mjs
    ├── folder_structures.txt
    ├── lib
    │   ├── supabase
    │   │   ├── admin.ts
    │   │   ├── client.ts
    │   │   ├── middleware.ts
    │   │   └── server.ts
    │   └── utils.ts
    ├── middleware.ts
    ├── next.config.ts
    ├── next-env.d.ts
    ├── package.json
    ├── pnpm-lock.yaml
    ├── pnpm-workspace.yaml
    ├── postcss.config.mjs
    ├── prisma
    │   └── schema.prisma
    ├── README.md
    ├── tsconfig.json
    └── types
        └── index.ts
    
    31 directories, 78 files
```

</details>

## 📬 Contact

This is a proprietary project developed for commercial use. The source code is hosted in a private repository to protect intellectual property.

If you are interested in the architecture or a demo:

- **Developer:** Ryhan Nalbert

- **LinkedIn:** [Ryhan Nalbert](https://www.linkedin.com/in/rnalbert/)

- **Email:** ryhannalbert@gmail.com
