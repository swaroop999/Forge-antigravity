# Project Rules & Stability Guardrails

- **Git Commits & Pushes**: Automatically add, commit, and push changes to git after completing any set of changes without asking for permission first, so the latest APK build gets triggered and released immediately.

- **Zero-Crash Native Dependency Rule (CRITICAL)**:
  - NEVER use raw `pnpm add <expo-package>` or `npm install <expo-package>` for any native or Expo module. Always use `npx expo install <package>` or explicitly pin the exact version matching the installed Expo SDK (e.g. SDK 54).
  - Raw package managers install `@latest`, which can be dozens of major versions ahead (e.g. `expo-image-picker@57` instead of `~17.0.11` on Expo SDK 54), causing fatal runtime JVM/JNI native crashes on startup (`ClassNotFoundException`, `NoClassDefFoundError`).

- **Prebuild & Manifest Integrity**:
  - Keep `android.permissions` in `app.config.ts` minimal (`["POST_NOTIFICATIONS"]`). Allow official Expo plugins to declare permissions to avoid deprecated permissions (`WRITE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE`) breaking Android 13+ devices.
  - Before pushing any changes touching `app.config.ts`, `package.json`, or native libraries, run:
    1. `npx tsc --noEmit` (ensure zero TypeScript compilation errors)
    2. `npx expo-doctor` (ensure zero major version mismatches and all peer dependencies like `expo-asset` are satisfied)
    3. `npx expo prebuild --no-install` (dry-run prebuild to confirm Android manifest and Gradle merge cleanly)

- **Defensive Runtime Architecture**:
  - All native event listeners (e.g., `Keyboard.addListener`), permissions requests, camera/gallery calls, and batch storage operations (`AsyncStorage.multiGet`) MUST be enclosed in `try / catch` blocks and guarded against empty arrays.
  - Root layouts (`app/_layout.tsx` and `app/(tabs)/_layout.tsx`) must never throw uncaught exceptions during mount.

## App Overview & Recent Architecture Context
- **Repository:** `https://github.com/swaroop999/Forge-antigravity`
- **Local Path:** `C:\Users\swaro\Desktop\test`
- **Tech Stack:** Expo SDK 54 (`~54.0.36`), React Native `0.81.5`, Expo Router `~6.0.24`, NativeWind `^4.2.1`, TypeScript, Lucide icons (`lucide-react-native`), Drizzle ORM + tRPC + Express + Supabase.
- **FORGE AI Coach:**
  - `app/(tabs)/ai-coach.tsx`: Main AI Coach chat interface (6th tab).
  - `lib/services/gemini-service.ts`: Gemini API service layer.
  - `app/settings.tsx`: API key management, usage tracking, and data export.
  - Builds dynamic system prompts from user profile, phase/day, nutrition, and tab-specific quick prompts (Dashboard, Nutrition, Training, Skincare, Hair, Discipline).
- **Recent UI/UX State:**
  - Modular Dashboard with compact hero gradient progress ring, 2x2 vitals grid, full-width quote card, and Forge & Naval dual quote tracks.
  - Lucide vector icons used app-wide; haptics disabled app-wide.
  - Nutrition water card and animated bottle fill styled in natural water blue (`#0EA5E9`).
  - Rest day moved from Wednesday to Sunday; posture demos plus priority durations, gaps, and schedules added.
  - Smooth tab/screen transitions, sliding sub-tab pill, fluid button springs, and scroll overscroll polish.
