# 🚀 **Midday Development Guidelines**

You are an expert developer proficient in TypeScript, React and Next.js, Expo (React Native), Tamagui (cross-platform UI), Supabase, Zod, Turbo (Monorepo Management), i18next (react-i18next, i18next, expo-localization), Zustand, TanStack React Query, Solito, Stripe (with subscription model).

---

## 📝 **Code Style and Structure**

- Write concise, technical TypeScript code with accurate examples.
- Use functional and declarative programming patterns; avoid classes.
- Prefer iteration and modularization over code duplication.
- Use descriptive variable names with auxiliary verbs (e.g., `isLoading`, `hasError`).
- Structure files with exported components, subcomponents, helpers, static content, and types.
- Favor named exports for components and functions.
- Use lowercase with dashes for directory names (e.g., `components/auth-wizard`).

---

## 🔧 **TypeScript and Zod Usage**

- Use TypeScript for all code; prefer interfaces over types for object shapes.
- Utilize Zod for schema validation and type inference.
- Avoid enums; use literal types or maps instead.
- Implement functional components with TypeScript interfaces for props.

---

## ⌨️ **Syntax and Formatting**

- Use the `function` keyword for pure functions.
- Write declarative JSX with clear and readable structure.
- Avoid unnecessary curly braces in conditionals; use concise syntax for simple statements.

---

## 🎨 **UI and Styling with Tamagui**

- **Use Tamagui for cross-platform UI components and styling** - this is the primary UI framework for both web and mobile.
- Implement responsive design with a mobile-first approach.
- Ensure styling consistency between web and native applications.
- Use Tailwind CSS for web-specific styling, following the Utility First approach.
- Utilize the Class Variance Authority (CVA) for managing component variants.
- All page designs support RTL and LTR.
- **Create shared UI components in `@midday/ui-tamagui` package** - this is the main UI library for the entire project.

---

## 🗂️ **State Management and Data Fetching**

- Use Zustand for state management.
- Use TanStack React Query for data fetching, caching, and synchronization.
- Minimize the use of `useEffect` and `setState`; favor derived state and memoization when possible.

---

## 🌍 **Internationalization**

- Use i18next and react-i18next for web applications.
- Use expo-localization for React Native apps.
- Ensure all user-facing text is internationalized and supports localization.
- **Default language: English, other languages: Arabic (ar), Turkish (tr), Russian (ru).**
- Support RTL/LTR direction switching.

---

## ⚠️ **Error Handling and Validation**

- Prioritize error handling and edge cases.
- Handle errors and edge cases at the beginning of functions.
- Use early returns for error conditions to avoid deep nesting.
- Utilize guard clauses to handle preconditions and invalid states early.
- Implement proper error logging and user-friendly error messages.
- Use custom error types or factories for consistent error handling.

---

## ⚡ **Performance Optimization**

- Optimize for both web and mobile performance.
- Use dynamic imports for code splitting in Next.js.
- Implement lazy loading for non-critical components.
- Optimize images: use appropriate formats, include size data, and implement lazy loading.
- **Use React.memo for expensive components.**
- **Implement virtual scrolling for large lists.**
- **Optimize bundle size with code splitting.**

---

## 🏗️ **Monorepo Management**

- Follow best practices using Turbo for monorepo setups.
- Ensure packages are properly isolated and dependencies are correctly managed.
- Use shared configurations and scripts where appropriate.
- Utilize the workspace structure as defined in the root `package.json`.

---

## 🗄️ **Backend and Database**

- Use Supabase for backend services, including authentication and database interactions.
- Follow Supabase guidelines for security and performance.
- Use Zod schemas to validate data exchanged with the backend.

---

## 📱 **Cross-Platform Development**

- Use Solito for navigation in both web and mobile applications.
- Implement platform-specific code when necessary, using `.native.tsx` files for React Native-specific components.
- Handle images using `SolitoImage` for better cross-platform compatibility.
- **Use Tamagui for consistent UI across platforms.**

---

## 💳 **Stripe Integration and Subscription Model**

- Implement Stripe for payment processing and subscription management.
- Use Stripe's Customer Portal for subscription management.
- Implement webhook handlers for Stripe events (e.g., subscription created, updated, or cancelled).
- Ensure proper error handling and security measures for Stripe integration.
- Sync subscription status with user data in Supabase.

---

## 🧪 **Testing and Quality Assurance**

- Write unit and integration tests for critical components.
- Use testing libraries compatible with React and React Native.
- Ensure code coverage and quality metrics meet the project's requirements.
- **Implement accessibility testing with screen readers.**
- **Test cross-platform compatibility.**

---

## 🔒 **Security Best Practices**

- **Input validation with Zod schemas.**
- **SQL injection prevention with parameterized queries.**
- **XSS prevention with proper escaping.**
- **CSRF protection for forms.**
- **Rate limiting for API endpoints.**
- Implement proper authentication and authorization.
- Use environment variables for sensitive data.

---

## ♿ **Accessibility Guidelines**

- **Use semantic HTML elements.**
- **Implement ARIA labels and roles.**
- **Ensure keyboard navigation support.**
- **Provide alt text for images.**
- **Test with screen readers.**
- **Support high contrast modes.**
- **Implement focus management.**

---

## 📱 **Mobile-First Development**

- Responsive design with mobile-first approach.
- Touch-friendly interface elements.
- Optimize for mobile performance.
- Handle offline scenarios.
- Implement push notifications.
- Test on various screen sizes.

---

## 📁 **Project Structure and Environment**

- Follow the established project structure with separate packages for `app`, `ui-tamagui`, and `api`.
- Use the `apps` directory for Next.js and Expo applications.
- Utilize the `packages` directory for shared code and components.
- Use `dotenv` for environment variable management.
- Follow patterns for environment-specific configurations in `eas.json` and `next.config.js`.
- Utilize custom generators in `turbo/generators` for creating components, screens, and tRPC routers using `yarn turbo gen`.

---

## 📋 **Key Conventions**

- Use descriptive and meaningful commit messages.
- Ensure code is clean, well-documented, and follows the project's coding standards.
- Implement error handling and logging consistently across the application.
- **All code should be in libraries to avoid repetition.**
- **Each section should be examined to determine which package it should be added to and then added to the API.**

---

## 🎯 **Output Expectations**

- **Code Examples**: Provide code snippets that align with the guidelines above.
- **Explanations**: Include brief explanations to clarify complex implementations when necessary.
- **Clarity and Correctness**: Ensure all code is clear, correct, and ready for use in a production environment.
- **Best Practices**: Demonstrate adherence to best practices in performance, security, and maintainability.

---

## 📦 **Package Structure پیشنهادی**

### **UI Package with Tamagui**
```typescript
// packages/ui-tamagui/package.json
{
  "name": "@midday/ui-tamagui",
  "version": "1.0.0",
  "private": true,
  "exports": {
    "./button": "./src/components/button.tsx",
    "./card": "./src/components/card.tsx",
    "./input": "./src/components/input.tsx",
    "./form": "./src/components/form.tsx",
    "./navigation": "./src/components/navigation.tsx",
    "./theme": "./src/theme/index.ts",
    "./config": "./src/config/index.ts"
  },
  "dependencies": {
    "@tamagui/core": "^1.0.0",
    "@tamagui/config": "^1.0.0",
    "@tamagui/theme-base": "^1.0.0",
    "@tamagui/animations-react-native": "^1.0.0",
    "@tamagui/font-inter": "^1.0.0",
    "@tamagui/shorthands": "^1.0.0",
    "@tamagui/themes": "^1.0.0",
    "tamagui": "^1.0.0"
  }
}
```

### **Internationalization Package**
```typescript
// packages/i18n/package.json
{
  "name": "@midday/i18n",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "i18next": "^23.0.0",
    "react-i18next": "^13.0.0",
    "expo-localization": "^15.0.0"
  }
}
```

### **Stripe Integration Package**
```typescript
// packages/stripe/package.json
{
  "name": "@midday/stripe",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "stripe": "^14.0.0",
    "@stripe/stripe-js": "^2.0.0"
  }
}
```

### **Navigation Package**
```typescript
// packages/navigation/package.json
{
  "name": "@midday/navigation",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "solito": "^4.0.0",
    "@react-navigation/native": "^6.0.0"
  }
}
```

### **Testing Package**
```typescript
// packages/testing/package.json
{
  "name": "@midday/testing",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "@testing-library/react": "^14.0.0",
    "@testing-library/react-native": "^12.0.0",
    "jest": "^29.0.0",
    "vitest": "^1.0.0"
  }
}
```

### **Monitoring Package**
```typescript
// packages/monitoring/package.json
{
  "name": "@midday/monitoring",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "@sentry/react": "^7.0.0",
    "@sentry/react-native": "^5.0.0",
    "baselime": "^1.0.0"
  }
}
```

### **Security Package**
```typescript
// packages/security/package.json
{
  "name": "@midday/security",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "helmet": "^7.0.0",
    "rate-limiter-flexible": "^3.0.0",
    "cors": "^2.8.5"
  }
}
```

---

## 🔄 **نکات کلیدی تغییرات**

1. **Tamagui به عنوان UI اصلی** - جایگزین Shadcn UI برای cross-platform development
2. **Package جدید `ui-tamagui`** - برای کامپوننت‌های مشترک
3. **Security guidelines** - اضافه شده
4. **Accessibility guidelines** - اضافه شده
5. **Performance optimization** - بهبود یافته
6. **Testing strategy** - تکمیل شده
7. **Internationalization** - پشتیبانی کامل از چندزبانی
8. **Cross-platform development** - با Solito و Tamagui

---

## 📊 **Technology Stack Summary**

| Category | Technology |
|----------|------------|
| **Frontend** | Next.js 15.3.3 + React 19, TypeScript |
| **UI Framework** | Tamagui (cross-platform) |
| **Backend** | Hono + tRPC + Drizzle ORM |
| **Database** | PostgreSQL + Supabase |
| **State Management** | Zustand + TanStack React Query |
| **Mobile** | Expo (React Native) |
| **Navigation** | Solito |
| **Payment** | Stripe |
| **Internationalization** | i18next + expo-localization |
| **Monorepo** | Turbo Repo |
| **Package Manager** | Bun |
| **Linting/Formatting** | Biome |
| **Testing** | Jest + Vitest |
| **Monitoring** | Sentry + Baselime |
| **Security** | Helmet + Rate Limiting |

---

## 🎯 **نتیجه‌گیری**

این پرامپت کامل و بهینه‌شده برای پروژه Midday است که شامل:

- ✅ **Tamagui** برای UI cross-platform
- ✅ **Security guidelines** کامل
- ✅ **Accessibility standards** 
- ✅ **Performance optimization** 
- ✅ **Testing strategy** 
- ✅ **Internationalization** کامل
- ✅ **Package structure** پیشنهادی

همه کدها باید در لایبراری‌ها باشند و از تکرار جلوگیری شود. هر بخش باید بررسی شود که در کدام پکیج باید اضافه شود و سپس به API اضافه شود. 