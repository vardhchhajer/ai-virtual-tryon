# Project Summary: ai-virtual-tryon

## Overview
`ai-virtual-tryon` is a web-based application built with Next.js that facilitates secure user authentication via OTP verification. The project leverages Gmail SMTP services to handle transactional email delivery for secure account access.

## Key Technologies
*   **Framework:** Next.js (React)
*   **Languages:** TypeScript, JavaScript
*   **Styling:** Tailwind CSS
*   **Runtime/Build:** Node.js, npm
*   **Deployment:** Docker, Vercel

## Architecture Overview
The project follows a standard Next.js framework architecture, utilizing API routes for server-side logic and React components for the frontend interface. The authentication flow is handled via a dedicated endpoint (`POST /api/auth/send-otp`) which interfaces directly with an external Gmail SMTP provider to trigger verification emails.

## Main Features
*   **OTP Authentication:** Secure generation and transmission of 6-digit one-time passwords.
*   **SMTP Integration:** Automated email delivery pipeline using Gmail.
*   **Responsive UI:** Styled with Tailwind CSS for cross-device compatibility.
*   **Containerized Deployment:** Docker support for consistent environment execution.

## Development Setup
1.  **Clone the repository:** `git clone <repository-url>`
2.  **Install dependencies:** `npm install`
3.  **Configure Environment Variables:** Create a `.env` file and populate the following keys:
    *   `GMAIL_USER`: Your Gmail address.
    *   `GMAIL_APP_PASSWORD`: Your Gmail App Password.
    *   `GOOGLE_APPLICATION_CREDENTIALS`: Path to service account credentials (if applicable).
4.  **Start development server:** `npm run dev`

## Key Design Decisions
*   **Next.js API Routes:** Chosen to keep the authentication logic server-side, ensuring sensitive credentials (SMTP passwords) are never exposed to the client.
*   **Gmail SMTP:** Utilized for reliable, low-latency email delivery without the immediate need for third-party transactional email services.
*   **Docker-first approach:** Ensures parity between development and production environments, simplifying the deployment process on platforms like Vercel or private cloud infrastructure.