# Architecture: ai-virtual-tryon

## 1. High-Level Architecture
The project follows a Next.js App Router architecture, utilizing serverless API routes for backend logic and a React-based frontend for the user interface.

```text
[Client Browser] 
      |
      | (HTTPS/POST)
      v
[Next.js API Route: /api/auth/send-otp]
      |
      | (SMTP Protocol)
      v
[Gmail SMTP Server]
```

## 2. Component Descriptions

*   **`app/api/`**: Contains server-side logic. The `auth/` directory handles authentication workflows, specifically the OTP generation and dispatching.
*   **`components/`**: Reusable UI components styled with Tailwind CSS.
*   **`hooks/`**: Custom React hooks to encapsulate business logic and state management for the try-on features.
*   **`lib/`**: Utility functions and shared configurations, including SMTP transport setup and credential management.
*   **`public/`**: Static assets and global resources.

## 3. Data Flow
1.  **Request Initiation**: The client sends a request to `/api/auth/send-otp` containing the user's email address.
2.  **OTP Generation**: The server-side route generates a cryptographically secure 6-digit numeric string.
3.  **SMTP Dispatch**: The application uses the configured `GMAIL_USER` and `GMAIL_APP_PASSWORD` to authenticate with Google's SMTP servers.
4.  **Delivery**: The OTP is sent via email to the user.
5.  **Response**: The API returns a success/failure status to the client.

## 4. Key Patterns
*   **Serverless API Routes**: Leveraging Next.js API routes to handle backend tasks without a persistent server process.
*   **Environment-Based Configuration**: Sensitive credentials are abstracted via environment variables to ensure security and portability.
*   **Functional Composition**: Logic is separated into `lib/` utilities to maintain clean, testable code within API routes.

## 5. Technology Choices & Rationale

| Technology | Rationale |
| :--- | :--- |
| **Next.js** | Provides a unified framework for both frontend and backend (API routes), simplifying deployment. |
| **TypeScript** | Ensures type safety and improves maintainability for complex logic. |
| **Tailwind CSS** | Facilitates rapid UI development with a utility-first approach. |
| **Nodemailer (Implicit)** | Standard industry choice for handling SMTP email delivery in Node.js environments. |
| **Docker** | Ensures environment parity across development and production stages. |
| **Vercel** | Optimized hosting platform for Next.js applications, providing seamless CI/CD and edge deployment. |

## 6. Environment Variables
The application requires the following variables to be configured in the deployment environment:

*   `GMAIL_USER`: The email address used to send OTPs.
*   `GMAIL_APP_PASSWORD`: An App Password generated via Google Account settings (required for SMTP authentication).
*   `GOOGLE_APPLICATION_CREDENTIALS`: Path or JSON string for service account authentication (if applicable to broader project features).