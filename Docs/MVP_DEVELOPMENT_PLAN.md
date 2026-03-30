# 🌱 Sprout - Baby Milestone Tracker
## MVP Development Plan

> **Version:** 1.0.0  
> **Platform:** iOS Only (React Native Expo)  
> **Architecture:** Clean Architecture + Feature-First  
> **Database:** Firebase Firestore with Local Persistence  
> **Auth:** Firebase Authentication  
> **Payments:** RevenueCat  

---

## 📋 Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Architecture](#3-architecture)
4. [Project Structure](#4-project-structure)
5. [Design System](#5-design-system)
6. [Data Models](#6-data-models)
7. [Feature Breakdown](#7-feature-breakdown)
8. [Screen Specifications](#8-screen-specifications)
9. [WHO/CDC Data Integration](#9-whocdc-data-integration)
10. [Security & Privacy](#10-security--privacy)
11. [App Store Compliance](#11-app-store-compliance)
12. [Development Phases](#12-development-phases)
13. [Testing Strategy](#13-testing-strategy)
14. [Performance Targets](#14-performance-targets)
15. [Post-MVP Roadmap](#15-post-mvp-roadmap)

---

## 1. Project Overview

### 1.1 Vision
"The clinically accurate baby tracker that removes parental anxiety."

### 1.2 MVP Core Features
| Feature | Description | Priority |
|---------|-------------|----------|
| Authentication | Apple, Email sign-in | P0 |
| Baby Profile | Create/edit baby with photo, DOB, gender | P0 |
| Growth Tracking | Weight, height, head circumference with WHO/CDC percentiles | P0 |
| Milestone Tracking | Motor, Cognitive, Social, Language milestones | P0 |
| Memories | Photo journal with milestone tagging | P0 |
| PDF Export | Growth report for pediatrician | P0 |
| Subscription | Premium features via RevenueCat | P0 |
| Offline Support | Full offline CRUD with auto-sync | P0 |

### 1.3 Excluded from MVP
- ❌ Feeding Log
- ❌ Sleep Tracker  
- ❌ Partner Sync (shared profiles)
- ❌ Multi-child support
- ❌ Video content/tutorials
- ❌ Doctor visit scheduling
- ❌ Vaccine tracking

---

## 2. Tech Stack

### 2.1 Core Framework
```
React Native: 0.79.x (New Architecture enabled by default)
Expo SDK: 55.x
TypeScript: 5.x
```

### 2.2 Dependencies

| Category | Package | Purpose |
|----------|---------|---------|
| **Navigation** | `@react-navigation/native` v7 | Stack, Tab, Modal navigation |
| **State Management** | `zustand` | Global state (lightweight, TypeScript-friendly) |
| **Server State** | `@tanstack/react-query` v5 | Firebase data caching, sync status |
| **Firebase** | `@react-native-firebase/app` | Core Firebase |
| | `@react-native-firebase/auth` | Authentication |
| | `@react-native-firebase/firestore` | Database with offline persistence |
| | `@react-native-firebase/storage` | Image storage |
| **Payments** | `react-native-purchases` | RevenueCat SDK |
| **Charts** | `victory-native` | Growth percentile charts |
| **Forms** | `react-hook-form` + `zod` | Form validation |
| **UI Components** | `react-native-reanimated` v3 | Animations |
| | `react-native-gesture-handler` | Gestures |
| | `expo-image` | Optimized image loading |
| | `expo-image-picker` | Photo selection |
| **PDF** | `react-native-pdf-lib` or `expo-print` | PDF generation |
| **Date** | `date-fns` | Date manipulation |
| **Icons** | `@expo/vector-icons` | Icon library |
| **Fonts** | `expo-font` | Quicksand + Open Sans |

### 2.3 Development Tools
```
ESLint + Prettier (Airbnb config)
Husky + lint-staged (pre-commit hooks)
Jest + React Native Testing Library
Detox (E2E testing)
```

---

## 3. Architecture

### 3.1 Clean Architecture Layers

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │   Screens   │  │ Components  │  │   Navigation        │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    APPLICATION LAYER                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │    Hooks    │  │   Stores    │  │   View Models       │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                      DOMAIN LAYER                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Entities   │  │  Use Cases  │  │ Repository Interface│  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                       DATA LAYER                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Repositories│  │ Data Sources│  │   DTOs/Mappers      │  │
│  │  (Impl)     │  │  (Firebase) │  │                     │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Data Flow
```
User Action → Screen → Hook → Use Case → Repository → Firebase
                ↑                              ↓
                └──────── React Query ←────────┘
```

### 3.3 State Management Strategy

| State Type | Solution | Example |
|------------|----------|---------|
| Server State | React Query | Baby data, milestones, growth records |
| UI State | useState/useReducer | Form inputs, modals, loading states |
| Global App State | Zustand | Current baby, auth state, theme |
| Navigation State | React Navigation | Screen stack, tab state |

---

## 4. Project Structure

```
src/
├── app/                          # Expo Router (if using) or entry
│   └── _layout.tsx
│
├── core/                         # Shared core utilities
│   ├── config/
│   │   ├── firebase.ts           # Firebase initialization
│   │   ├── revenueCat.ts         # RevenueCat setup
│   │   └── constants.ts          # App constants
│   │
│   ├── theme/
│   │   ├── colors.ts             # Color palette
│   │   ├── typography.ts         # Font styles
│   │   ├── spacing.ts            # Spacing scale
│   │   └── index.ts              # Theme export
│   │
│   ├── hooks/
│   │   ├── useNetworkStatus.ts   # Online/offline detection
│   │   ├── useAppState.ts        # App foreground/background
│   │   └── useKeyboard.ts        # Keyboard handling
│   │
│   ├── utils/
│   │   ├── date.ts               # Date formatting helpers
│   │   ├── validation.ts         # Zod schemas
│   │   ├── percentile.ts         # WHO/CDC calculations
│   │   └── pdf.ts                # PDF generation
│   │
│   └── types/
│       └── index.ts              # Global type definitions
│
├── components/                   # Shared UI components
│   ├── ui/                       # Atomic components
│   │   ├── Button/
│   │   │   ├── Button.tsx
│   │   │   ├── Button.styles.ts
│   │   │   └── index.ts
│   │   ├── Input/
│   │   ├── Card/
│   │   ├── Avatar/
│   │   ├── Badge/
│   │   ├── ProgressBar/
│   │   └── Modal/
│   │
│   ├── charts/                   # Chart components
│   │   ├── GrowthChart/
│   │   └── PercentileChart/
│   │
│   └── layout/                   # Layout components
│       ├── Screen/
│       ├── Header/
│       └── TabBar/
│
├── features/                     # Feature modules
│   │
│   ├── auth/
│   │   ├── screens/
│   │   │   ├── LoginScreen.tsx
│   │   │   └── OnboardingScreen.tsx
│   │   ├── components/
│   │   │   ├── SocialLoginButton.tsx
│   │   │   └── AuthForm.tsx
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── services/
│   │   │   └── authService.ts
│   │   └── types/
│   │       └── auth.types.ts
│   │
│   ├── baby/
│   │   ├── screens/
│   │   │   └── BabySetupScreen.tsx
│   │   ├── components/
│   │   │   ├── BabyAvatar.tsx
│   │   │   └── BabyForm.tsx
│   │   ├── hooks/
│   │   │   └── useBaby.ts
│   │   ├── services/
│   │   │   └── babyService.ts
│   │   ├── repositories/
│   │   │   └── babyRepository.ts
│   │   └── types/
│   │       └── baby.types.ts
│   │
│   ├── growth/
│   │   ├── screens/
│   │   │   └── GrowthScreen.tsx
│   │   ├── components/
│   │   │   ├── GrowthForm.tsx
│   │   │   ├── GrowthCard.tsx
│   │   │   ├── PercentileIndicator.tsx
│   │   │   └── GrowthChart.tsx
│   │   ├── hooks/
│   │   │   ├── useGrowth.ts
│   │   │   └── usePercentile.ts
│   │   ├── services/
│   │   │   ├── growthService.ts
│   │   │   └── percentileService.ts
│   │   ├── data/
│   │   │   ├── who-weight-boys.json
│   │   │   ├── who-weight-girls.json
│   │   │   ├── who-height-boys.json
│   │   │   ├── who-height-girls.json
│   │   │   ├── who-head-boys.json
│   │   │   └── who-head-girls.json
│   │   └── types/
│   │       └── growth.types.ts
│   │
│   ├── milestones/
│   │   ├── screens/
│   │   │   └── MilestonesScreen.tsx
│   │   ├── components/
│   │   │   ├── MilestoneCard.tsx
│   │   │   ├── MilestoneCategory.tsx
│   │   │   ├── MilestoneProgress.tsx
│   │   │   └── MilestoneFilter.tsx
│   │   ├── hooks/
│   │   │   └── useMilestones.ts
│   │   ├── services/
│   │   │   └── milestoneService.ts
│   │   ├── data/
│   │   │   └── milestones.json      # CDC milestone data
│   │   └── types/
│   │       └── milestone.types.ts
│   │
│   ├── memories/
│   │   ├── screens/
│   │   │   └── MemoriesScreen.tsx
│   │   ├── components/
│   │   │   ├── MemoryCard.tsx
│   │   │   ├── MemoryGrid.tsx
│   │   │   ├── MemoryForm.tsx
│   │   │   └── MilestoneTag.tsx
│   │   ├── hooks/
│   │   │   └── useMemories.ts
│   │   ├── services/
│   │   │   └── memoryService.ts
│   │   └── types/
│   │       └── memory.types.ts
│   │
│   ├── home/
│   │   ├── screens/
│   │   │   └── HomeScreen.tsx
│   │   ├── components/
│   │   │   ├── BabySummaryCard.tsx
│   │   │   ├── QuickStats.tsx
│   │   │   ├── RecentMilestones.tsx
│   │   │   └── GrowthSnapshot.tsx
│   │   └── hooks/
│   │       └── useHomeDashboard.ts
│   │
│   ├── profile/
│   │   ├── screens/
│   │   │   └── ProfileScreen.tsx
│   │   ├── components/
│   │   │   ├── SettingsItem.tsx
│   │   │   ├── SubscriptionCard.tsx
│   │   │   └── ExportButton.tsx
│   │   └── hooks/
│   │       └── useProfile.ts
│   │
│   └── subscription/
│       ├── screens/
│       │   └── PaywallScreen.tsx
│       ├── components/
│       │   ├── PlanCard.tsx
│       │   ├── FeatureList.tsx
│       │   └── PriceTag.tsx
│       ├── hooks/
│       │   └── useSubscription.ts
│       └── services/
│           └── subscriptionService.ts
│
├── navigation/
│   ├── RootNavigator.tsx         # Main navigator
│   ├── AuthNavigator.tsx         # Auth flow
│   ├── MainNavigator.tsx         # Tab navigator
│   └── types.ts                  # Navigation types
│
├── services/                     # Shared services
│   ├── firebase/
│   │   ├── firestore.ts          # Firestore helpers
│   │   └── storage.ts            # Storage helpers
│   └── pdf/
│       └── reportGenerator.ts    # PDF report generation
│
└── assets/
    ├── fonts/
    │   ├── Quicksand-Regular.ttf
    │   ├── Quicksand-Medium.ttf
    │   ├── Quicksand-SemiBold.ttf
    │   ├── Quicksand-Bold.ttf
    │   ├── OpenSans-Regular.ttf
    │   ├── OpenSans-Medium.ttf
    │   ├── OpenSans-SemiBold.ttf
    │   └── OpenSans-Bold.ttf
    ├── images/
    │   ├── logo.png
    │   ├── onboarding/
    │   └── illustrations/
    └── icons/
```

---

## 5. Design System

### 5.1 Color Palette

```typescript
// src/core/theme/colors.ts

export const colors = {
  // Primary - Trust & Calm
  primary: {
    50: '#E8F4FD',
    100: '#C5E3FA',
    200: '#9ED0F6',
    300: '#77BDF2',
    400: '#5AAEEF',
    500: '#4A90E2',  // Main primary
    600: '#4282D4',
    700: '#3871C1',
    800: '#2E61AF',
    900: '#1E4691',
  },

  // Secondary - Neutral Gray
  secondary: {
    50: '#F8F9FA',
    100: '#F1F3F4',
    200: '#E8EAED',
    300: '#DADCE0',
    400: '#BDC1C6',
    500: '#6D788A',  // Main secondary
    600: '#5F6B7A',
    700: '#4D5761',
    800: '#3C4451',
    900: '#2D333B',
  },

  // Tertiary - Purple (Premium feel)
  tertiary: {
    50: '#F3F1F8',
    100: '#E1DCEE',
    200: '#CDC4E3',
    300: '#B9ACD8',
    400: '#A99ACF',
    500: '#7C719C',  // Main tertiary
    600: '#6E6390',
    700: '#5D5380',
    800: '#4D4470',
    900: '#362F55',
  },

  // Neutral - Background
  neutral: {
    50: '#FDFBF7',   // Main background (cream)
    100: '#FAF7F2',
    200: '#F5F1E8',
    white: '#FFFFFF',
    black: '#000000',
  },

  // Semantic Colors
  success: {
    light: '#D4EDDA',
    main: '#28A745',
    dark: '#1E7E34',
  },

  warning: {
    light: '#FFF3CD',
    main: '#FFC107',
    dark: '#D39E00',
  },

  error: {
    light: '#F8D7DA',
    main: '#DC3545',
    dark: '#BD2130',
  },

  info: {
    light: '#D1ECF1',
    main: '#17A2B8',
    dark: '#117A8B',
  },

  // Milestone Status Colors
  milestone: {
    achieved: '#28A745',    // Green
    inProgress: '#FFC107',  // Yellow
    notYet: '#6C757D',      // Gray
    delayed: '#DC3545',     // Red (alert)
  },

  // Percentile Colors
  percentile: {
    excellent: '#28A745',   // 75th+
    good: '#4A90E2',        // 25th-75th
    monitor: '#FFC107',     // 10th-25th
    concern: '#DC3545',     // Below 10th
  },
} as const;
```

### 5.2 Typography

```typescript
// src/core/theme/typography.ts

export const fontFamily = {
  heading: {
    regular: 'Quicksand-Regular',
    medium: 'Quicksand-Medium',
    semiBold: 'Quicksand-SemiBold',
    bold: 'Quicksand-Bold',
  },
  body: {
    regular: 'OpenSans-Regular',
    medium: 'OpenSans-Medium',
    semiBold: 'OpenSans-SemiBold',
    bold: 'OpenSans-Bold',
  },
} as const;

export const fontSize = {
  xs: 12,
  sm: 14,
  base: 16,
  lg: 18,
  xl: 20,
  '2xl': 24,
  '3xl': 30,
  '4xl': 36,
  '5xl': 48,
} as const;

export const lineHeight = {
  tight: 1.2,
  normal: 1.5,
  relaxed: 1.75,
} as const;

export const textStyles = {
  // Headings (Quicksand)
  h1: {
    fontFamily: fontFamily.heading.bold,
    fontSize: fontSize['4xl'],
    lineHeight: lineHeight.tight,
  },
  h2: {
    fontFamily: fontFamily.heading.bold,
    fontSize: fontSize['3xl'],
    lineHeight: lineHeight.tight,
  },
  h3: {
    fontFamily: fontFamily.heading.semiBold,
    fontSize: fontSize['2xl'],
    lineHeight: lineHeight.tight,
  },
  h4: {
    fontFamily: fontFamily.heading.semiBold,
    fontSize: fontSize.xl,
    lineHeight: lineHeight.normal,
  },
  h5: {
    fontFamily: fontFamily.heading.medium,
    fontSize: fontSize.lg,
    lineHeight: lineHeight.normal,
  },

  // Body (Open Sans)
  bodyLarge: {
    fontFamily: fontFamily.body.regular,
    fontSize: fontSize.lg,
    lineHeight: lineHeight.relaxed,
  },
  body: {
    fontFamily: fontFamily.body.regular,
    fontSize: fontSize.base,
    lineHeight: lineHeight.normal,
  },
  bodySmall: {
    fontFamily: fontFamily.body.regular,
    fontSize: fontSize.sm,
    lineHeight: lineHeight.normal,
  },
  caption: {
    fontFamily: fontFamily.body.regular,
    fontSize: fontSize.xs,
    lineHeight: lineHeight.normal,
  },

  // Labels
  label: {
    fontFamily: fontFamily.body.medium,
    fontSize: fontSize.sm,
    lineHeight: lineHeight.normal,
  },
  labelSmall: {
    fontFamily: fontFamily.body.medium,
    fontSize: fontSize.xs,
    lineHeight: lineHeight.normal,
  },

  // Buttons
  buttonLarge: {
    fontFamily: fontFamily.heading.semiBold,
    fontSize: fontSize.lg,
  },
  button: {
    fontFamily: fontFamily.heading.semiBold,
    fontSize: fontSize.base,
  },
  buttonSmall: {
    fontFamily: fontFamily.heading.medium,
    fontSize: fontSize.sm,
  },
} as const;
```

### 5.3 Spacing System

```typescript
// src/core/theme/spacing.ts

export const spacing = {
  0: 0,
  1: 4,
  2: 8,
  3: 12,
  4: 16,
  5: 20,
  6: 24,
  7: 28,
  8: 32,
  10: 40,
  12: 48,
  16: 64,
  20: 80,
} as const;

export const borderRadius = {
  none: 0,
  sm: 4,
  md: 8,
  lg: 12,
  xl: 16,
  '2xl': 24,
  full: 9999,
} as const;

export const shadow = {
  sm: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 1 },
    shadowOpacity: 0.05,
    shadowRadius: 2,
    elevation: 1,
  },
  md: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 3,
  },
  lg: {
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 4 },
    shadowOpacity: 0.15,
    shadowRadius: 8,
    elevation: 5,
  },
} as const;
```

---

## 6. Data Models

### 6.1 Firestore Collections Structure

```
firestore/
├── users/
│   └── {userId}/
│       ├── profile: { ... }
│       ├── settings: { ... }
│       ├── subscription: { ... }
│       │
│       └── babies/
│           └── {babyId}/
│               ├── profile: { ... }
│               │
│               ├── growthRecords/
│               │   └── {recordId}: { ... }
│               │
│               ├── milestones/
│               │   └── {milestoneId}: { ... }
│               │
│               └── memories/
│                   └── {memoryId}: { ... }
```

### 6.2 TypeScript Interfaces

```typescript
// src/core/types/index.ts

// ========== USER ==========
interface User {
  id: string;
  email: string;
  displayName: string | null;
  photoURL: string | null;
  authProvider: 'apple' | 'email';
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

interface UserSettings {
  userId: string;
  unitSystem: 'metric' | 'imperial';
  notifications: {
    milestoneReminders: boolean;
    growthReminders: boolean;
    weeklyDigest: boolean;
  };
  language: string;
  theme: 'light' | 'dark' | 'system';
}

interface Subscription {
  userId: string;
  status: 'active' | 'expired' | 'trial' | 'free';
  plan: 'free' | 'monthly' | 'yearly' | 'lifetime';
  expiresAt: Timestamp | null;
  revenueCatId: string;
  originalPurchaseDate: Timestamp | null;
}

// ========== BABY ==========
interface Baby {
  id: string;
  userId: string;
  name: string;
  gender: 'male' | 'female';
  dateOfBirth: Timestamp;
  photoURL: string | null;
  dueDate?: Timestamp;          // For premature baby age adjustment
  isPremature: boolean;
  birthWeight?: number;         // grams
  birthHeight?: number;         // cm
  birthHeadCircumference?: number; // cm
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

// ========== GROWTH ==========
interface GrowthRecord {
  id: string;
  babyId: string;
  date: Timestamp;
  ageInDays: number;            // Calculated from DOB
  
  // Measurements (metric stored, converted for display)
  weight: number | null;        // grams
  height: number | null;        // cm
  headCircumference: number | null; // cm
  
  // Calculated percentiles
  weightPercentile: number | null;
  heightPercentile: number | null;
  headPercentile: number | null;
  
  notes: string | null;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

// ========== MILESTONES ==========
type MilestoneCategory = 'motor' | 'cognitive' | 'social' | 'language';

type MilestoneStatus = 'achieved' | 'in_progress' | 'not_yet';

interface MilestoneDefinition {
  id: string;
  category: MilestoneCategory;
  title: string;
  description: string;
  ageRangeStart: number;        // months
  ageRangeEnd: number;          // months
  redFlagAge: number;           // months - when to suggest consulting pediatrician
  order: number;                // Display order
}

interface BabyMilestone {
  id: string;
  babyId: string;
  milestoneId: string;          // Reference to MilestoneDefinition
  status: MilestoneStatus;
  achievedDate: Timestamp | null;
  notes: string | null;
  photoURL: string | null;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

// ========== MEMORIES ==========
interface Memory {
  id: string;
  babyId: string;
  title: string;
  description: string | null;
  date: Timestamp;
  photoURL: string;
  thumbnailURL: string;         // Smaller version for grid
  linkedMilestoneId: string | null;
  tags: string[];
  isFavorite: boolean;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}
```

### 6.3 Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Helper functions
    function isAuthenticated() {
      return request.auth != null;
    }
    
    function isOwner(userId) {
      return isAuthenticated() && request.auth.uid == userId;
    }
    
    function isValidBaby() {
      return request.resource.data.keys().hasAll(['name', 'gender', 'dateOfBirth'])
        && request.resource.data.name is string
        && request.resource.data.name.size() > 0
        && request.resource.data.name.size() <= 50
        && request.resource.data.gender in ['male', 'female'];
    }
    
    // User documents
    match /users/{userId} {
      allow read, write: if isOwner(userId);
      
      // Baby subcollection
      match /babies/{babyId} {
        allow read: if isOwner(userId);
        allow create: if isOwner(userId) && isValidBaby();
        allow update, delete: if isOwner(userId);
        
        // Growth records
        match /growthRecords/{recordId} {
          allow read, write: if isOwner(userId);
        }
        
        // Milestones
        match /milestones/{milestoneId} {
          allow read, write: if isOwner(userId);
        }
        
        // Memories
        match /memories/{memoryId} {
          allow read, write: if isOwner(userId);
        }
      }
    }
    
    // Deny all other access
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

---

## 7. Feature Breakdown

### 7.1 Authentication Feature

| Component | Description |
|-----------|-------------|
| **LoginScreen** | Social login button (Apple), email input |
| **SocialLoginButton** | Reusable button with provider icon |
| **AuthForm** | Email/password form with validation |
| **useAuth hook** | Firebase auth state management |
| **authService** | Firebase auth operations |

**User Flow:**
```
App Launch → Check Auth State → 
  ├── Authenticated → Check Baby Exists →
  │     ├── Yes → Home Screen
  │     └── No → Onboarding (Baby Setup)
  │
  └── Not Authenticated → Login Screen →
        ├── Apple Sign In
        └── Email Sign In
```

**Requirements:**
- [ ] Sign in with Apple (required for App Store)
- [ ] Email/Password authentication
- [ ] Remember login state
- [ ] Secure token storage (Keychain)
- [ ] Sign out functionality
- [ ] Account deletion (App Store requirement)

---

### 7.2 Baby Profile Feature

| Component | Description |
|-----------|-------------|
| **BabySetupScreen** | Onboarding form for new baby |
| **BabyForm** | Form with photo, name, DOB, gender |
| **BabyAvatar** | Circular photo with edit overlay |
| **useBaby hook** | Baby CRUD operations |

**Data Fields:**
- Photo (optional)
- Name (required, max 50 chars)
- Date of Birth (required, date picker)
- Gender (required, male/female)
- Premature toggle (optional)
- Due Date (if premature)
- Birth measurements (optional)

**Requirements:**
- [ ] Photo upload to Firebase Storage
- [ ] Image compression before upload
- [ ] Date picker (max: today)
- [ ] Age calculation helper
- [ ] Adjusted age for premature babies
- [ ] Form validation with Zod

---

### 7.3 Growth Tracking Feature

| Component | Description |
|-----------|-------------|
| **GrowthScreen** | Main growth dashboard |
| **GrowthForm** | Modal to add new measurement |
| **GrowthCard** | Individual measurement display |
| **GrowthChart** | Line chart with percentile curves |
| **PercentileIndicator** | Visual percentile badge |
| **useGrowth hook** | Growth data operations |
| **usePercentile hook** | WHO/CDC calculations |

**Measurements:**
- Weight (kg/lb conversion)
- Height (cm/inch conversion)
- Head Circumference (cm/inch)

**Chart Features:**
- Line graph showing baby's curve
- WHO percentile lines (3rd, 15th, 50th, 85th, 97th)
- Tap data points to view details
- Toggle between weight/height/head

**Alerts:**
- ⚠️ Crossing 2+ percentile lines (up or down)
- 🔴 Below 3rd or above 97th percentile
- Suggests pediatrician consultation (no diagnosis)

**Requirements:**
- [ ] WHO percentile data integration (0-5 years)
- [ ] Metric/Imperial unit conversion
- [ ] Interactive charts with Victory Native
- [ ] Percentile calculation algorithm
- [ ] Historical data list view
- [ ] Add/Edit/Delete measurements
- [ ] Offline data entry

---

### 7.4 Milestone Tracking Feature

| Component | Description |
|-----------|-------------|
| **MilestonesScreen** | Category tabs with milestone list |
| **MilestoneCategory** | Category header with progress |
| **MilestoneCard** | Individual milestone item |
| **MilestoneProgress** | Circular progress indicator |
| **MilestoneFilter** | Filter by status/category |
| **useMilestones hook** | Milestone operations |

**Categories:**
1. **Motor** - Rolling, sitting, crawling, walking
2. **Cognitive** - Object permanence, problem-solving
3. **Social** - Smiling, attachment, stranger anxiety
4. **Language** - Cooing, babbling, first words

**Milestone Data Structure:**
- Title
- Description
- Age range (typical)
- Red flag age (when to consult)
- Status (Achieved / In Progress / Not Yet)
- Achievement date
- Optional photo
- Notes

**UI Design:**
- Horizontal category tabs (from UI)
- List of milestones per category
- Status toggle (checkmark/yellow/gray)
- Age indicator badge
- Progress bar per category

**Requirements:**
- [ ] CDC milestone data (0-5 years)
- [ ] Category filtering
- [ ] Status toggle
- [ ] Achievement date tracking
- [ ] Photo attachment per milestone
- [ ] Red flag alerts for delays
- [ ] Search milestones
- [ ] Progress percentage per category

---

### 7.5 Memories Feature

| Component | Description |
|-----------|-------------|
| **MemoriesScreen** | Photo grid with filters |
| **MemoryCard** | Photo thumbnail with title |
| **MemoryForm** | Add/Edit memory modal |
| **MemoryDetail** | Full-screen photo view |
| **MilestoneTag** | Link to achieved milestone |
| **useMemories hook** | Memory CRUD operations |

**Features:**
- Grid layout (3 columns)
- Add photo from camera/library
- Title and description
- Date selector
- Link to milestone (optional)
- Custom tags
- Favorite toggle
- Share to social media

**Requirements:**
- [ ] Image picker (camera + library)
- [ ] Image compression
- [ ] Thumbnail generation
- [ ] Firebase Storage upload
- [ ] Grid with lazy loading
- [ ] Pull-to-refresh
- [ ] Filter by month/milestone
- [ ] Share image functionality

---

### 7.6 Home Dashboard Feature

| Component | Description |
|-----------|-------------|
| **HomeScreen** | Main dashboard |
| **BabySummaryCard** | Baby photo, name, age |
| **QuickStats** | Key metrics cards |
| **RecentMilestones** | Last achieved milestones |
| **GrowthSnapshot** | Mini growth chart |
| **useHomeDashboard hook** | Aggregated data |

**Dashboard Sections:**
1. Baby header (photo, name, age in months/weeks)
2. Quick actions (Add growth, Log milestone, Add memory)
3. Growth summary (Latest percentiles)
4. Recent milestones (Last 3 achieved)
5. Upcoming milestones (Next expected)
6. Memory highlights (Recent photos)

**Requirements:**
- [ ] Real-time data aggregation
- [ ] Age calculation display
- [ ] Quick action buttons
- [ ] Navigation to features
- [ ] Offline data display

---

### 7.7 Profile & Settings Feature

| Component | Description |
|-----------|-------------|
| **ProfileScreen** | Settings and profile management |
| **SettingsItem** | Reusable settings row |
| **SubscriptionCard** | Current plan display |
| **ExportButton** | PDF export trigger |
| **useProfile hook** | Profile operations |

**Settings Options:**
- Edit baby profile
- Unit system (Metric/Imperial)
- Notifications preferences
- Export PDF report
- Subscription management
- Privacy policy
- Terms of service
- App version
- Sign out
- Delete account

**Requirements:**
- [ ] Edit baby profile
- [ ] Unit preference persistence
- [ ] Notification toggles
- [ ] PDF generation
- [ ] Legal document links
- [ ] RevenueCat subscription portal
- [ ] Account deletion flow

---

### 7.8 Subscription/Paywall Feature

| Component | Description |
|-----------|-------------|
| **PaywallScreen** | Subscription options |
| **PlanCard** | Monthly/Yearly plan display |
| **FeatureList** | Premium features comparison |
| **PriceTag** | Localized pricing |
| **useSubscription hook** | RevenueCat integration |

**Plans:**
| Plan | Price | Features |
|------|-------|----------|
| Free | $0 | Basic tracking, 1 photo/month |
| Monthly | $X.XX | Unlimited photos, PDF export, Charts |
| Yearly | $XX.XX | Same as monthly, 2 months free |

**Premium Features:**
- Unlimited memory photos
- PDF report export
- Advanced charts
- Growth alerts
- Ad-free experience

**Requirements:**
- [ ] RevenueCat SDK integration
- [ ] Product configuration
- [ ] Purchase flow
- [ ] Restore purchases
- [ ] Subscription status check
- [ ] Paywall UI (from design)
- [ ] Free trial option

---

### 7.9 PDF Export Feature

| Component | Description |
|-----------|-------------|
| **reportGenerator** | PDF generation service |
| **GrowthReportTemplate** | PDF layout template |

**PDF Contents:**
1. Baby info header
2. Growth summary table
3. Percentile charts
4. Milestone checklist
5. Recent measurements list
6. Generated date

**Requirements:**
- [ ] PDF generation library
- [ ] Template styling
- [ ] Chart image export
- [ ] Share sheet integration
- [ ] Save to Files app

---

## 8. Screen Specifications

### 8.1 Login Screen

**Reference:** `UI/login page.jpg`

```
┌─────────────────────────────────┐
│                                 │
│         [Sprout Logo]           │
│                                 │
│    "Track your baby's growth    │
│     with clinical accuracy"     │
│                                 │
│   ┌───────────────────────────┐ │
│   │  🍎 Continue with Apple   │ │
│   └───────────────────────────┘ │
│                                 │
│            ── or ──             │
│                                 │
│   ┌───────────────────────────┐ │
│   │  📧 Continue with Email   │ │
│   └───────────────────────────┘ │
│                                 │
│    By continuing, you agree to  │
│    Terms & Privacy Policy       │
│                                 │
└─────────────────────────────────┘
```

---

### 8.2 Onboarding / Baby Setup Screen

**Reference:** `UI/Start page.jpg`

```
┌─────────────────────────────────┐
│  ←                              │
│                                 │
│     "Let's meet your baby"      │
│                                 │
│         ┌─────────┐             │
│         │  📷     │             │
│         │  Add    │             │
│         │  Photo  │             │
│         └─────────┘             │
│                                 │
│   Baby's Name                   │
│   ┌───────────────────────────┐ │
│   │                           │ │
│   └───────────────────────────┘ │
│                                 │
│   Date of Birth                 │
│   ┌───────────────────────────┐ │
│   │  Select date        📅    │ │
│   └───────────────────────────┘ │
│                                 │
│   Gender                        │
│   ┌──────────┐  ┌──────────┐   │
│   │   Boy    │  │   Girl   │   │
│   └──────────┘  └──────────┘   │
│                                 │
│   [ ] Born premature            │
│                                 │
│   ┌───────────────────────────┐ │
│   │       Get Started         │ │
│   └───────────────────────────┘ │
│                                 │
└─────────────────────────────────┘
```

---

### 8.3 Home Screen

**Reference:** `UI/home page.jpg`

```
┌─────────────────────────────────┐
│                          ⚙️    │
│                                 │
│   ┌─────────────────────────┐   │
│   │  👶  Emma                │   │
│   │      3 months, 2 weeks   │   │
│   │                          │   │
│   │  ┌─────┐ ┌─────┐ ┌─────┐│   │
│   │  │ 6.2 │ │ 62  │ │ 41  ││   │
│   │  │ kg  │ │ cm  │ │ cm  ││   │
│   │  │ 65% │ │ 72% │ │ 58% ││   │
│   │  └─────┘ └─────┘ └─────┘│   │
│   └─────────────────────────┘   │
│                                 │
│   Recent Milestones             │
│   ┌─────────────────────────┐   │
│   │ ✅ First Smile    Day 42│   │
│   │ ✅ Holds Head     Day 58│   │
│   │ 🟡 Rolling Over   In... │   │
│   └─────────────────────────┘   │
│                                 │
│   Quick Actions                 │
│   ┌──────┐ ┌──────┐ ┌──────┐   │
│   │ +📏  │ │ +🎯  │ │ +📷  │   │
│   │Growth│ │Mile. │ │Memory│   │
│   └──────┘ └──────┘ └──────┘   │
│                                 │
├─────────────────────────────────┤
│  🏠    📈    🎯    📷    👤    │
│ Home  Growth Miles Memory Prof │
└─────────────────────────────────┘
```

---

### 8.4 Growth Screen

**Reference:** `UI/Growth page.jpg`

```
┌─────────────────────────────────┐
│  ←  Growth Tracking        + ➕ │
│                                 │
│  ┌─────────────────────────────┐│
│  │     📈 GROWTH CHART         ││
│  │                             ││
│  │   [Line chart with          ││
│  │    percentile curves]       ││
│  │                             ││
│  │   97th ─────────────        ││
│  │   85th ─────────────        ││
│  │   50th ─────●───────        ││
│  │   15th ─────────────        ││
│  │   3rd  ─────────────        ││
│  │                             ││
│  │   0   1   2   3   4  months ││
│  └─────────────────────────────┘│
│                                 │
│  [Weight] [Height] [Head]       │
│                                 │
│  Latest Measurements            │
│  ┌─────────────────────────────┐│
│  │ Mar 15  6.2kg  62cm  41cm  ││
│  │         65%    72%   58%   ││
│  ├─────────────────────────────┤│
│  │ Feb 28  5.8kg  60cm  40cm  ││
│  │         62%    70%   55%   ││
│  └─────────────────────────────┘│
│                                 │
├─────────────────────────────────┤
│  🏠    📈    🎯    📷    👤    │
└─────────────────────────────────┘
```

---

### 8.5 Milestones Screen

**Reference:** `UI/Milestones page.jpg`

```
┌─────────────────────────────────┐
│  ←  Milestones            🔍   │
│                                 │
│  [Motor] [Cognitive] [Social] [Language]
│                                 │
│  Motor Development    75% ████░│
│                                 │
│  ┌─────────────────────────────┐│
│  │ ✅ Lifts head when on       ││
│  │    tummy                    ││
│  │    Typical: 1-2 months      ││
│  │    Achieved: Feb 12         ││
│  ├─────────────────────────────┤│
│  │ ✅ Holds head steady        ││
│  │    Typical: 2-4 months      ││
│  │    Achieved: Mar 5          ││
│  ├─────────────────────────────┤│
│  │ 🟡 Rolls from tummy to back ││
│  │    Typical: 3-5 months      ││
│  │    Status: In Progress      ││
│  ├─────────────────────────────┤│
│  │ ⏳ Sits without support     ││
│  │    Typical: 5-7 months      ││
│  │    Status: Not yet          ││
│  └─────────────────────────────┘│
│                                 │
├─────────────────────────────────┤
│  🏠    📈    🎯    📷    👤    │
└─────────────────────────────────┘
```

---

### 8.6 Memories Screen

**Reference:** `UI/memory page.jpg`

```
┌─────────────────────────────────┐
│  ←  Memories              + ➕  │
│                                 │
│  March 2024                     │
│  ┌───────┬───────┬───────┐     │
│  │ 📷    │ 📷    │ 📷    │     │
│  │       │       │       │     │
│  │First  │Bath   │Smile  │     │
│  │Steps  │Time   │       │     │
│  ├───────┼───────┼───────┤     │
│  │ 📷    │ 📷    │ 📷    │     │
│  │       │       │       │     │
│  │       │       │       │     │
│  └───────┴───────┴───────┘     │
│                                 │
│  February 2024                  │
│  ┌───────┬───────┬───────┐     │
│  │ 📷    │ 📷    │ 📷    │     │
│  │       │       │       │     │
│  │       │       │       │     │
│  └───────┴───────┴───────┘     │
│                                 │
├─────────────────────────────────┤
│  🏠    📈    🎯    📷    👤    │
└─────────────────────────────────┘
```

---

### 8.7 Profile Screen

**Reference:** `UI/profile page.jpg`

```
┌─────────────────────────────────┐
│  ←  Profile                     │
│                                 │
│         ┌─────────┐             │
│         │  👶     │             │
│         │  Emma   │             │
│         └─────────┘             │
│                                 │
│  Baby Profile                   │
│  ┌─────────────────────────────┐│
│  │ Edit Baby Profile        → ││
│  └─────────────────────────────┘│
│                                 │
│  Preferences                    │
│  ┌─────────────────────────────┐│
│  │ Units           Metric   → ││
│  │ Notifications              ││
│  │ Export PDF Report       → ││
│  └─────────────────────────────┘│
│                                 │
│  Subscription                   │
│  ┌─────────────────────────────┐│
│  │ Current Plan: Free       → ││
│  │ Upgrade to Premium          ││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │ Privacy Policy           → ││
│  │ Terms of Service         → ││
│  │ Sign Out                    ││
│  │ Delete Account              ││
│  └─────────────────────────────┘│
│                                 │
├─────────────────────────────────┤
│  🏠    📈    🎯    📷    👤    │
└─────────────────────────────────┘
```

---

### 8.8 Paywall Screen

**Reference:** `UI/paywall.jpg`

```
┌─────────────────────────────────┐
│  ✕                              │
│                                 │
│       🌱 Go Premium             │
│                                 │
│   Unlock all features for       │
│   your baby's journey           │
│                                 │
│  ┌─────────────────────────────┐│
│  │ ✓ Unlimited photo memories  ││
│  │ ✓ PDF reports for doctor    ││
│  │ ✓ Advanced growth charts    ││
│  │ ✓ Growth alerts             ││
│  │ ✓ Ad-free experience        ││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │        YEARLY               ││
│  │   $XX.XX/year               ││
│  │   (Save 2 months!)          ││
│  │       [BEST VALUE]          ││
│  └─────────────────────────────┘│
│                                 │
│  ┌─────────────────────────────┐│
│  │        MONTHLY              ││
│  │   $X.XX/month               ││
│  └─────────────────────────────┘│
│                                 │
│  ┌───────────────────────────┐  │
│  │     Start Free Trial      │  │
│  └───────────────────────────┘  │
│                                 │
│   Restore Purchases             │
│                                 │
└─────────────────────────────────┘
```

---

## 9. WHO/CDC Data Integration

### 9.1 Data Sources

**WHO Growth Standards (0-5 years):**
- Source: https://www.who.int/tools/child-growth-standards/standards
- Data files: Weight-for-age, Length/Height-for-age, Head circumference-for-age
- Separate tables for boys and girls
- Format: Age (days/months) → Percentile values (3, 15, 50, 85, 97)

**CDC Milestones:**
- Source: https://www.cdc.gov/ncbddd/actearly/milestones/
- Categories: Motor, Cognitive, Social, Language
- Age ranges: 2 months to 5 years
- Format: Milestone → Typical age range → Red flag age

### 9.2 Data Structure

```typescript
// src/features/growth/data/who-weight-boys.json
{
  "source": "WHO",
  "type": "weight-for-age",
  "gender": "male",
  "unit": "kg",
  "data": [
    {
      "ageDays": 0,
      "L": 0.3487,
      "M": 3.3464,
      "S": 0.14602,
      "P3": 2.5,
      "P15": 2.9,
      "P50": 3.3,
      "P85": 3.9,
      "P97": 4.3
    },
    // ... more data points
  ]
}

// src/features/milestones/data/milestones.json
{
  "source": "CDC",
  "version": "2024",
  "milestones": [
    {
      "id": "motor_001",
      "category": "motor",
      "title": "Lifts head when on tummy",
      "description": "When placed on tummy, baby can lift and hold head up briefly",
      "ageRangeStartMonths": 1,
      "ageRangeEndMonths": 2,
      "redFlagAgeMonths": 4,
      "order": 1
    },
    // ... more milestones
  ]
}
```

### 9.3 Percentile Calculation Algorithm

```typescript
// LMS Method for calculating percentiles
// Z-score = ((value/M)^L - 1) / (L * S)
// Percentile = normalCDF(Z-score) * 100

function calculatePercentile(
  value: number,
  L: number,
  M: number,
  S: number
): number {
  const zScore = (Math.pow(value / M, L) - 1) / (L * S);
  const percentile = normalCDF(zScore) * 100;
  return Math.round(percentile);
}

function normalCDF(z: number): number {
  const a1 = 0.254829592;
  const a2 = -0.284496736;
  const a3 = 1.421413741;
  const a4 = -1.453152027;
  const a5 = 1.061405429;
  const p = 0.3275911;

  const sign = z < 0 ? -1 : 1;
  z = Math.abs(z) / Math.sqrt(2);

  const t = 1.0 / (1.0 + p * z);
  const y = 1.0 - ((((a5 * t + a4) * t + a3) * t + a2) * t + a1) * t * Math.exp(-z * z);

  return 0.5 * (1.0 + sign * y);
}
```

### 9.4 Data Files Required

| File | Content | Size Est. |
|------|---------|-----------|
| `who-weight-boys.json` | Weight percentiles for boys 0-1856 days | ~50KB |
| `who-weight-girls.json` | Weight percentiles for girls 0-1856 days | ~50KB |
| `who-height-boys.json` | Height percentiles for boys 0-1856 days | ~50KB |
| `who-height-girls.json` | Height percentiles for girls 0-1856 days | ~50KB |
| `who-head-boys.json` | Head circumference for boys 0-1856 days | ~50KB |
| `who-head-girls.json` | Head circumference for girls 0-1856 days | ~50KB |
| `milestones.json` | CDC milestone definitions (~100 milestones) | ~30KB |

**Total:** ~330KB (bundled with app)

---

## 10. Security & Privacy

### 10.1 Data Protection

| Aspect | Implementation |
|--------|----------------|
| **Authentication** | Firebase Auth with secure token storage |
| **Data Encryption** | Firestore encryption at rest and in transit |
| **Photo Storage** | Firebase Storage with user-scoped access |
| **Local Storage** | Keychain for sensitive data (iOS) |
| **API Security** | Firestore Security Rules (user-scoped) |

### 10.2 Privacy Requirements

- [ ] Privacy Policy URL (required for App Store)
- [ ] Terms of Service URL
- [ ] Data deletion capability
- [ ] No third-party data sharing
- [ ] COPPA compliance (child data)
- [ ] Minimal data collection
- [ ] No advertising SDK in MVP

### 10.3 App Tracking Transparency

```typescript
// No tracking in MVP - declare in App Store Connect:
// - Analytics: None
// - Advertising: None
// - Tracking: No
```

---

## 11. App Store Compliance

### 11.1 Required Implementations

| Requirement | Implementation |
|-------------|----------------|
| **Sign in with Apple** | Required (using social login) |
| **Account Deletion** | Settings → Delete Account flow |
| **Privacy Policy** | Link in login + settings |
| **Terms of Service** | Link in login + settings |
| **Restore Purchases** | Button on paywall |
| **Subscription Info** | Clear pricing, terms visible |

### 11.2 App Store Guidelines Checklist

- [ ] 1.2 - User Generated Content: Photo moderation not needed (private)
- [ ] 2.1 - App Completeness: All features functional
- [ ] 2.3 - Accurate Metadata: Screenshots match app
- [ ] 3.1.1 - In-App Purchase: RevenueCat compliance
- [ ] 3.1.2 - Subscriptions: Clear terms, easy cancellation
- [ ] 4.2 - Minimum Functionality: Core features work offline
- [ ] 5.1.1 - Data Collection: Privacy labels accurate
- [ ] 5.1.2 - Data Use: No selling user data
- [ ] 5.1.4 - Kids Category: Consider if targeting this category

### 11.3 Privacy Nutrition Labels

```
Data Linked to You:
- Email Address (Account)
- Name (Account)
- Photos (User Content)
- Health Data (Baby growth metrics)

Data Not Collected:
- Location
- Browsing History
- Advertising Data
```

---

## 12. Development Phases

### Phase 1: Project Setup (Week 1)
```
□ Initialize Expo project with TypeScript
□ Configure ESLint, Prettier, Husky
□ Set up project structure
□ Configure Firebase project
  □ Authentication
  □ Firestore
  □ Storage
□ Set up RevenueCat
□ Install and configure dependencies
□ Set up navigation skeleton
□ Implement theme system
□ Load custom fonts (Quicksand, Open Sans)
□ Create base UI components
  □ Button
  □ Input
  □ Card
  □ Screen wrapper
```

### Phase 2: Authentication (Week 2)
```
□ Implement Firebase Auth service
□ Sign in with Apple
□ Email/Password authentication
□ Auth state persistence
□ Create LoginScreen UI
□ Auth navigation flow
□ Error handling
□ Loading states
```

### Phase 3: Baby Profile & Onboarding (Week 2-3)
```
□ Baby data model & repository
□ Create BabySetupScreen
□ Photo picker integration
□ Image upload to Firebase Storage
□ Form validation with Zod
□ Firestore CRUD operations
□ Navigation after setup
□ Edit baby profile
```

### Phase 4: Growth Tracking (Week 3-4)
```
□ Import WHO percentile data
□ Percentile calculation service
□ Growth record data model
□ GrowthScreen UI
□ Add measurement modal
□ Victory Native charts setup
□ Percentile curve rendering
□ Baby growth line overlay
□ Measurement history list
□ Unit conversion (metric/imperial)
□ Offline support testing
```

### Phase 5: Milestone Tracking (Week 4-5)
```
□ Import CDC milestone data
□ Milestone data model
□ MilestonesScreen UI
□ Category tabs
□ Milestone card component
□ Status toggle functionality
□ Progress calculation
□ Achievement date tracking
□ Photo attachment (optional)
□ Red flag alerts
□ Search functionality
```

### Phase 6: Memories (Week 5-6)
```
□ Memory data model
□ MemoriesScreen UI
□ Photo grid layout
□ Add memory flow
□ Image picker
□ Image compression
□ Firebase Storage upload
□ Thumbnail generation
□ Milestone linking
□ Monthly grouping
□ Lazy loading / pagination
```

### Phase 7: Home Dashboard (Week 6)
```
□ HomeScreen UI
□ Baby summary card
□ Quick stats aggregation
□ Recent milestones widget
□ Growth snapshot
□ Quick action buttons
□ Pull to refresh
□ Navigation integration
```

### Phase 8: Profile & Settings (Week 7)
```
□ ProfileScreen UI
□ Settings items
□ Unit preference toggle
□ Notification settings
□ Sign out flow
□ Delete account flow
□ Legal document links
□ App version display
```

### Phase 9: Subscription (Week 7-8)
```
□ RevenueCat configuration
□ Product setup in App Store Connect
□ PaywallScreen UI
□ Purchase flow
□ Restore purchases
□ Subscription status check
□ Premium feature gating
□ Free vs Premium logic
```

### Phase 10: PDF Export (Week 8)
```
□ PDF template design
□ Growth data compilation
□ Chart image export
□ Milestone summary
□ PDF generation
□ Share sheet integration
□ Premium feature gate
```

### Phase 11: Polish & Testing (Week 9-10)
```
□ UI polish and animations
□ Error boundary implementation
□ Offline mode testing
□ Performance optimization
□ Unit tests for services
□ Integration tests
□ E2E tests (critical flows)
□ Bug fixes
□ Accessibility improvements
```

### Phase 12: Launch Prep (Week 10-11)
```
□ App Store Connect setup
□ Screenshots (6.7", 6.5", 5.5")
□ App description
□ Keywords optimization
□ Privacy policy page
□ Terms of service page
□ TestFlight beta testing
□ Bug fixes from beta
□ Final submission
```

---

## 13. Testing Strategy

### 13.1 Testing Pyramid

```
        ╱╲
       ╱  ╲
      ╱ E2E╲        10% - Critical user flows
     ╱──────╲
    ╱        ╲
   ╱Integration╲    30% - Feature integration
  ╱────────────╲
 ╱              ╲
╱   Unit Tests   ╲  60% - Services, utils, hooks
╱────────────────╲
```

### 13.2 Unit Tests

```typescript
// Services to test:
- authService.test.ts
- percentileService.test.ts
- growthService.test.ts
- milestoneService.test.ts

// Utils to test:
- date.test.ts
- validation.test.ts
- percentile.test.ts

// Hooks to test:
- usePercentile.test.ts
- useGrowth.test.ts
```

### 13.3 Integration Tests

```typescript
// Feature flows:
- auth.integration.test.ts
- baby-profile.integration.test.ts
- growth-tracking.integration.test.ts
- milestone-tracking.integration.test.ts
```

### 13.4 E2E Tests (Detox)

```typescript
// Critical flows:
- onboarding.e2e.ts       // Login → Baby setup → Home
- add-growth.e2e.ts       // Add measurement → View chart
- complete-milestone.e2e.ts // Mark milestone → View progress
- purchase.e2e.ts         // Paywall → Purchase (sandbox)
```

---

## 14. Performance Targets

| Metric | Target | Tool |
|--------|--------|------|
| App Launch (cold) | < 2 seconds | Flipper |
| Screen Transition | < 300ms | React DevTools |
| Chart Render | < 500ms | Performance Monitor |
| Image Load | < 1 second | expo-image |
| Offline Sync | < 5 seconds | Manual testing |
| Bundle Size | < 50MB | EAS Build |
| Memory Usage | < 150MB | Xcode Instruments |

### 14.1 Optimization Strategies

- [ ] Lazy load screens with React.lazy
- [ ] Memoize expensive calculations
- [ ] Use FlatList for long lists
- [ ] Compress images before upload
- [ ] Cache WHO/CDC data
- [ ] Use React Query for server state
- [ ] Enable Hermes engine
- [ ] Use New Architecture (Fabric)

---

## 15. Post-MVP Roadmap

### Phase 2 Features (v1.1)
- Multi-child support
- Feeding log (breastfeeding timer, bottle tracking)
- Sleep tracker
- Weekly/Monthly digest emails

### Phase 3 Features (v1.2)
- Partner sync (shared profiles)
- Doctor visit scheduling
- Vaccine tracking
- Push notifications

### Phase 4 Features (v2.0)
- Android support
- Apple Watch companion
- Widget support
- AI-powered insights
- Community features

---

## 📎 Appendix

### A. Environment Variables

```bash
# .env (not committed)
FIREBASE_API_KEY=xxx
FIREBASE_AUTH_DOMAIN=xxx
FIREBASE_PROJECT_ID=xxx
FIREBASE_STORAGE_BUCKET=xxx
FIREBASE_MESSAGING_SENDER_ID=xxx
FIREBASE_APP_ID=xxx

REVENUECAT_API_KEY_IOS=xxx
```

### B. Useful Commands

```bash
# Development
npx expo start --ios

# Build
eas build --platform ios --profile preview

# Submit
eas submit --platform ios

# Tests
npm run test
npm run test:e2e
```

### C. Key Documentation Links

- [Expo Documentation](https://docs.expo.dev/)
- [Firebase React Native](https://rnfirebase.io/)
- [RevenueCat React Native](https://docs.revenuecat.com/docs/reactnative)
- [WHO Growth Standards](https://www.who.int/tools/child-growth-standards)
- [CDC Milestones](https://www.cdc.gov/ncbddd/actearly/milestones/)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

---

**Document Version:** 1.0  
**Last Updated:** March 2026  
**Author:** Development Team
