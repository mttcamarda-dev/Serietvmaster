# CLAUDE.md - AI Assistant Guide for Serietvmaster

## Project Overview

**Serietvmaster** is a production-ready mobile social network for TV series enthusiasts, available on iOS and Android platforms. Users can manage their watchlists, track watched series, and compare viewing habits with friends.

**Last Updated:** 2026-01-22
**Repository:** mttcamarda-dev/Serietvmaster
**Target Platforms:** iOS App Store, Google Play Store
**Project Status:** Initial Development → Production Deployment

### Core Features

- **Watchlist Management**: Users can add series to their personal watchlist
- **Watch Tracking**: Track watched episodes and series progress
- **Social Features**: Connect with friends and compare watch history
- **Series Discovery**: Browse and search TV series using TMDB data

### Product Goals

- Production-ready app (NOT a demo/prototype)
- Professional UX/UI design
- Scalable architecture for growth
- App Store compliance (iOS & Android)
- Real-time social interactions

---

## Table of Contents

1. [Technology Stack](#technology-stack)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Key Conventions](#key-conventions)
5. [Common Tasks](#common-tasks)
6. [Testing Guidelines](#testing-guidelines)
7. [Security Considerations](#security-considerations)
8. [Deployment & Publishing](#deployment--publishing)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## Technology Stack

### Frontend - Flutter

**Language:** Dart
**Framework:** Flutter (stable channel)
**Target Platforms:** iOS 12+, Android 6.0+ (API 23+)

**Key Flutter Packages:**
- `flutter_riverpod` or `provider` - State management
- `go_router` - Navigation and routing
- `cached_network_image` - Image caching
- `shared_preferences` - Local storage
- `http` or `dio` - HTTP client
- `flutter_launcher_icons` - App icons
- `flutter_native_splash` - Splash screen

### Backend - Supabase

**Database:** PostgreSQL (via Supabase)
**Authentication:** Supabase Auth (email, social logins)
**Storage:** Supabase Storage (profile pictures, etc.)
**Real-time:** Supabase Realtime (live updates)

**Supabase Client:**
- `supabase_flutter` - Official Dart client

### External APIs

**TMDB API (The Movie Database)**
- Series metadata (titles, descriptions, posters)
- Episode information
- Ratings and reviews
- Search functionality

**Required API Key:** TMDB API v3

### Development Tools

- **Version Control:** Git & GitHub
- **CI/CD:** GitHub Actions (automated testing, builds)
- **Code Quality:** Dart analyzer, flutter_lints
- **Testing:** flutter_test, integration_test, mockito
- **App Distribution:** Fastlane (iOS/Android automation)
- **Environment Management:** flutter_dotenv

### Production Services

- **Backend:** Supabase (hosted)
- **Analytics:** Firebase Analytics or Mixpanel
- **Crash Reporting:** Sentry or Firebase Crashlytics
- **Push Notifications:** Firebase Cloud Messaging (FCM)

---

## Codebase Structure

Standard Flutter project structure with clean architecture principles:

```
Serietvmaster/
├── lib/
│   ├── main.dart                    # App entry point
│   ├── app.dart                     # App widget configuration
│   │
│   ├── core/                        # Core functionality
│   │   ├── config/                  # App configuration
│   │   │   ├── env_config.dart      # Environment variables
│   │   │   ├── theme.dart           # App theme
│   │   │   └── routes.dart          # Route definitions
│   │   ├── constants/               # App constants
│   │   ├── utils/                   # Helper functions
│   │   └── errors/                  # Error handling
│   │
│   ├── features/                    # Feature-based modules
│   │   ├── auth/                    # Authentication
│   │   │   ├── data/               # Data layer
│   │   │   ├── domain/             # Business logic
│   │   │   └── presentation/       # UI layer
│   │   ├── series/                  # Series browsing & details
│   │   ├── watchlist/              # Watchlist management
│   │   ├── tracking/               # Watch tracking
│   │   ├── social/                 # Friend features
│   │   └── profile/                # User profile
│   │
│   ├── shared/                      # Shared widgets & services
│   │   ├── widgets/                # Reusable UI components
│   │   ├── models/                 # Shared data models
│   │   └── services/               # Shared services
│   │       ├── supabase_service.dart
│   │       ├── tmdb_service.dart
│   │       └── storage_service.dart
│   │
│   └── providers/                   # State management providers
│
├── test/                            # Unit & widget tests
├── integration_test/                # Integration tests
├── android/                         # Android native code
├── ios/                             # iOS native code
├── assets/                          # Static assets
│   ├── images/
│   ├── icons/
│   └── fonts/
├── .env.example                     # Environment variables template
├── .env                             # Environment variables (gitignored)
├── pubspec.yaml                     # Dependencies
├── analysis_options.yaml            # Linting rules
├── CLAUDE.md                        # This file
└── README.md                        # Project documentation
```

### Key Directories

- **`lib/core/`**: Core utilities, configuration, and shared functionality
- **`lib/features/`**: Feature modules using clean architecture (data/domain/presentation)
- **`lib/shared/`**: Reusable components across features
- **`lib/providers/`**: Riverpod/Provider state management
- **`test/`**: Unit and widget tests
- **`integration_test/`**: End-to-end integration tests
- **`android/` & `ios/`**: Platform-specific native configurations

---

## Development Workflow

### Branch Strategy

- **Main/Master Branch**: Production-ready code
- **Development Branch**: Integration branch for features
- **Feature Branches**: Use format `feature/description` or `claude/session-id`
- **Bugfix Branches**: Use format `bugfix/description`

### Git Workflow

1. **Always work on feature branches**
   ```bash
   git checkout -b claude/feature-name-session-id
   ```

2. **Commit frequently with clear messages**
   ```bash
   git add .
   git commit -m "feat: add series tracking functionality"
   ```

3. **Push to remote with tracking**
   ```bash
   git push -u origin claude/branch-name
   ```

4. **Create pull requests** when features are complete

### Commit Message Convention

Follow conventional commits format:

- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes (formatting)
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: implement user authentication with JWT`

---

## Key Conventions

### Code Style - Dart/Flutter

1. **Naming Conventions (Dart Style Guide)**
   - Classes/Enums/Typedefs: `PascalCase` (e.g., `SeriesModel`, `WatchStatus`)
   - Variables/Functions/Parameters: `camelCase` (e.g., `getUserWatchlist`, `seriesId`)
   - Constants: `lowerCamelCase` (e.g., `kDefaultPadding`, `apiBaseUrl`)
   - Files: `snake_case.dart` (e.g., `series_service.dart`, `watchlist_screen.dart`)
   - Private members: prefix with `_` (e.g., `_privateMethod`, `_internalState`)

2. **File Organization**
   - One class per file (exceptions for small related classes)
   - Group imports: Dart SDK → Flutter → External packages → Internal
   - Max file length: ~300-400 lines
   - Use `part of` for splitting large files when necessary

3. **Widget Structure**
   - Extract widgets when they exceed 100 lines or are reused
   - Use `const` constructors whenever possible (performance)
   - Prefer composition over inheritance
   - StatelessWidget by default, StatefulWidget when state needed

4. **Comments & Documentation**
   - Use `///` for documentation comments (shows in IDE tooltips)
   - Add doc comments for public APIs, classes, and complex functions
   - Use `//` for inline explanations only when logic is non-obvious
   - Example:
     ```dart
     /// Fetches series details from TMDB API.
     ///
     /// Returns [Series] if successful, throws [ApiException] on error.
     Future<Series> getSeriesDetails(int seriesId) async {
       // Implementation
     }
     ```

5. **Error Handling**
   - Use try-catch for async operations
   - Create custom exceptions (e.g., `ApiException`, `AuthException`)
   - Provide user-friendly error messages in UI
   - Log errors with proper context for debugging
   - Example:
     ```dart
     try {
       final series = await tmdbService.getSeries(id);
       return series;
     } on ApiException catch (e) {
       logger.error('Failed to fetch series: $e');
       rethrow;
     } catch (e) {
       throw ApiException('Unexpected error: $e');
     }
     ```

### Code Quality Standards

- **DRY Principle**: Extract reusable widgets and functions
- **KISS Principle**: Simple, readable code over clever solutions
- **SOLID Principles**: Especially Single Responsibility for widgets
- **No dead code**: Remove unused imports, variables, and commented code
- **Type safety**: Use Dart's strong typing, avoid `dynamic` unless necessary
- **Null safety**: Use sound null safety (`String?` vs `String`)
- **Performance**:
  - Use `const` widgets
  - Avoid rebuilds with proper state management
  - Lazy load lists with `ListView.builder`
  - Cache network images


## Common Tasks

### Setting Up the Development Environment

```bash
# 1. Install Flutter SDK
# Download from https://flutter.dev/docs/get-started/install
# Add to PATH and verify installation
flutter doctor

# 2. Clone the repository
git clone <repository-url>
cd Serietvmaster

# 3. Install dependencies
flutter pub get

# 4. Set up environment variables
cp .env.example .env
# Edit .env with your API keys:
# - SUPABASE_URL
# - SUPABASE_ANON_KEY
# - TMDB_API_KEY

# 5. Run code generation (if using freezed, json_serializable, etc.)
flutter pub run build_runner build --delete-conflicting-outputs

# 6. Verify setup
flutter doctor
flutter devices

# 7. Run the app
flutter run
```

### Flutter Development Commands

```bash
# Run app on specific device
flutter run -d <device-id>
flutter run -d chrome          # Web
flutter run -d ios             # iOS simulator
flutter run -d android         # Android emulator

# Hot reload (press 'r' in terminal while app is running)
# Hot restart (press 'R' in terminal)

# Run in release mode
flutter run --release

# Clean build artifacts
flutter clean

# Update dependencies
flutter pub get
flutter pub upgrade

# Format code
flutter format lib/

# Analyze code for issues
flutter analyze

# Generate icons
flutter pub run flutter_launcher_icons

# Generate splash screen
flutter pub run flutter_native_splash:create
```

### Running Tests

```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/features/auth/auth_test.dart

# Run tests with coverage
flutter test --coverage

# View coverage report (requires lcov)
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html

# Run integration tests
flutter test integration_test/app_test.dart

# Run integration tests on device
flutter drive \
  --driver=test_driver/integration_test.dart \
  --target=integration_test/app_test.dart
```

### Building for Production

```bash
# Build APK (Android)
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk

# Build App Bundle (Android - recommended for Play Store)
flutter build appbundle --release
# Output: build/app/outputs/bundle/release/app-release.aab

# Build iOS (requires macOS and Xcode)
flutter build ios --release
# Then open ios/Runner.xcworkspace in Xcode to archive

# Build for web
flutter build web --release

# Check app size
flutter build apk --analyze-size
flutter build appbundle --analyze-size
```

### Supabase Setup

```bash
# Install Supabase CLI (optional but recommended)
npm install -g supabase

# Login to Supabase
supabase login

# Link to project
supabase link --project-ref <your-project-ref>

# Pull database schema
supabase db pull

# Generate Dart types from database (if using supabase_flutter)
supabase gen types dart > lib/core/types/database_types.dart
```

### Code Generation

```bash
# Generate code once
flutter pub run build_runner build

# Generate and watch for changes
flutter pub run build_runner watch

# Clean and regenerate
flutter pub run build_runner build --delete-conflicting-outputs
```

---

## Testing Guidelines

### Test Coverage Goals

- **Unit Tests**: 70%+ coverage for business logic
- **Widget Tests**: All custom widgets and screens
- **Integration Tests**: Critical user flows (auth, watchlist, social)
- **Golden Tests**: UI consistency across updates (optional but recommended)

### Testing Principles

1. **Test behavior, not implementation**
2. **Write tests for bug fixes** before fixing
3. **Keep tests isolated and independent**
4. **Use descriptive test names**
5. **Mock external dependencies** (Supabase, TMDB API)
6. **Test edge cases and error states**

### Test Structure - Flutter

#### Unit Tests (Business Logic)

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';

void main() {
  group('SeriesService', () {
    late SeriesService seriesService;
    late MockTmdbClient mockClient;

    setUp(() {
      mockClient = MockTmdbClient();
      seriesService = SeriesService(mockClient);
    });

    test('should fetch series details successfully', () async {
      // Arrange
      final seriesId = 123;
      final expectedSeries = Series(id: seriesId, title: 'Test Series');
      when(mockClient.getSeries(seriesId))
          .thenAnswer((_) async => expectedSeries);

      // Act
      final result = await seriesService.getSeriesDetails(seriesId);

      // Assert
      expect(result, equals(expectedSeries));
      verify(mockClient.getSeries(seriesId)).called(1);
    });

    test('should throw exception on API error', () async {
      // Arrange
      when(mockClient.getSeries(any))
          .thenThrow(ApiException('Network error'));

      // Act & Assert
      expect(
        () => seriesService.getSeriesDetails(123),
        throwsA(isA<ApiException>()),
      );
    });
  });
}
```

#### Widget Tests (UI Components)

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('SeriesCard Widget', () {
    testWidgets('should display series title and poster', (tester) async {
      // Arrange
      final series = Series(
        id: 1,
        title: 'Breaking Bad',
        posterPath: '/poster.jpg',
      );

      // Act
      await tester.pumpWidget(
        MaterialApp(
          home: Scaffold(
            body: SeriesCard(series: series),
          ),
        ),
      );

      // Assert
      expect(find.text('Breaking Bad'), findsOneWidget);
      expect(find.byType(CachedNetworkImage), findsOneWidget);
    });

    testWidgets('should navigate to details on tap', (tester) async {
      // Test navigation behavior
    });
  });
}
```

#### Integration Tests (User Flows)

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('end-to-end test', () {
    testWidgets('user can login and add series to watchlist', (tester) async {
      // Launch app
      await tester.pumpWidget(MyApp());
      await tester.pumpAndSettle();

      // Login
      await tester.enterText(find.byKey(Key('email_field')), 'test@example.com');
      await tester.enterText(find.byKey(Key('password_field')), 'password123');
      await tester.tap(find.byKey(Key('login_button')));
      await tester.pumpAndSettle();

      // Navigate to series
      await tester.tap(find.text('Browse Series'));
      await tester.pumpAndSettle();

      // Add to watchlist
      await tester.tap(find.byIcon(Icons.add).first);
      await tester.pumpAndSettle();

      // Verify
      expect(find.text('Added to watchlist'), findsOneWidget);
    });
  });
}
```

### Mocking External Services

Use `mockito` or `mocktail` for mocking:

```dart
// Generate mocks
// In test file, add:
@GenerateMocks([TmdbService, SupabaseService])

// Then run:
// flutter pub run build_runner build

// Use in tests:
final mockTmdb = MockTmdbService();
when(mockTmdb.searchSeries(any)).thenAnswer((_) async => []);
```

### Test Organization

```
test/
├── core/
│   ├── utils/
│   └── config/
├── features/
│   ├── auth/
│   │   ├── auth_service_test.dart
│   │   └── login_screen_test.dart
│   ├── series/
│   └── watchlist/
├── shared/
│   ├── widgets/
│   └── services/
└── helpers/
    ├── test_helpers.dart
    └── mock_data.dart
```

---

## Security Considerations

### Critical Security Rules for Flutter + Supabase

1. **API Keys & Secrets Management**
   - **NEVER commit `.env` file** - Add to `.gitignore`
   - Use `flutter_dotenv` for environment variables
   - Store secrets in `.env`:
     ```
     SUPABASE_URL=your_supabase_url
     SUPABASE_ANON_KEY=your_anon_key
     TMDB_API_KEY=your_tmdb_key
     ```
   - Use `.env.example` as template (with placeholder values)
   - For production: Use platform-specific secure storage or CI/CD secrets

2. **Authentication & Authorization (Supabase)**
   - **Never store passwords** - Use Supabase Auth
   - Implement proper session management via Supabase client
   - Use Row Level Security (RLS) policies in PostgreSQL
   - Validate user permissions on backend (RLS), not just client
   - Example RLS policy:
     ```sql
     -- Users can only read their own watchlist
     CREATE POLICY "Users can view own watchlist"
       ON watchlist FOR SELECT
       USING (auth.uid() = user_id);
     ```

3. **Data Validation**
   - **Client-side validation** for UX (immediate feedback)
   - **Server-side validation** via RLS and database constraints (security)
   - Validate user input before sending to Supabase
   - Use Dart's type system to enforce data integrity
   - Example:
     ```dart
     // Validate before saving
     if (email.isEmpty || !email.contains('@')) {
       throw ValidationException('Invalid email');
     }
     ```

4. **Network Security**
   - **Always use HTTPS** - Supabase enforces this
   - Pin SSL certificates in production (optional but recommended)
   - Implement timeout for network requests
   - Handle network errors gracefully
   - Don't log sensitive data (tokens, passwords)

5. **Supabase-Specific Security**
   - **Use anon key** in client (public, safe to expose)
   - **Never use service_role key** in client code
   - Enable RLS on all tables (Supabase will warn if disabled)
   - Use Supabase Auth for user management
   - Implement proper logout to clear sessions
   - Example RLS setup:
     ```sql
     -- Enable RLS
     ALTER TABLE series_watchlist ENABLE ROW LEVEL SECURITY;

     -- Policy for inserting
     CREATE POLICY "Users can insert own watchlist"
       ON series_watchlist FOR INSERT
       WITH CHECK (auth.uid() = user_id);
     ```

6. **Mobile-Specific Security**
   - **Secure local storage**: Use `flutter_secure_storage` for sensitive data
   - Don't store tokens in SharedPreferences (not encrypted)
   - Enable code obfuscation for production builds
   - Use ProGuard (Android) and App Transport Security (iOS)
   - Implement certificate pinning for API calls (advanced)

7. **Common Vulnerabilities**
   - **Injection**: Supabase handles SQL injection via parameterized queries
   - **XSS**: Sanitize user-generated content displayed in app
   - **Data Exposure**: Don't log sensitive info, clear sensitive data on logout
   - **Insecure Storage**: Never store passwords or tokens in plain text
   - **Weak Auth**: Enforce password strength, implement 2FA (via Supabase)

8. **TMDB API Security**
   - Store API key in `.env`, not hardcoded
   - Use server-side proxy if API key exposure is a concern
   - Respect TMDB rate limits (implement caching)
   - Don't expose API responses with sensitive data

9. **Dependencies & Updates**
   - Regularly update Flutter SDK and packages
   - Run `flutter pub outdated` to check for updates
   - Review package security: Check pub.dev scores and changelogs
   - Avoid packages with low health scores or maintenance issues

10. **App Store Compliance**
    - Implement privacy policy (required by App Store & Play Store)
    - Add data handling disclosure
    - Request permissions properly with clear explanations
    - Implement "Delete Account" functionality (GDPR requirement)
    - Example:
      ```dart
      // Request permission with context
      if (await Permission.camera.request().isGranted) {
        // Use camera
      }
      ```

### Security Checklist for Production

- [ ] All API keys in `.env`, not hardcoded
- [ ] `.env` added to `.gitignore`
- [ ] RLS enabled on all Supabase tables
- [ ] Proper RLS policies for each table
- [ ] Input validation on client and server
- [ ] HTTPS enforced everywhere
- [ ] Secure storage for tokens (flutter_secure_storage)
- [ ] Code obfuscation enabled (`--obfuscate --split-debug-info`)
- [ ] No sensitive data in logs
- [ ] Privacy policy implemented
- [ ] Delete account functionality
- [ ] Session timeout implemented
- [ ] All dependencies updated

---

## AI Assistant Guidelines

### When Working on This Codebase

#### 1. Always Read Before Modifying

- **NEVER** propose changes without reading the file first
- Understand existing patterns and conventions
- Check related files for context

#### 2. Use TodoWrite for Complex Tasks

For tasks with 3+ steps:
```
1. Research existing implementation
2. Design the solution
3. Implement core functionality
4. Add tests
5. Update documentation
```

#### 3. Avoid Over-Engineering

- Only add what's requested
- Don't refactor unrelated code
- Keep solutions simple and focused
- No premature abstractions

#### 4. Security First

- Validate all inputs
- Prevent injection attacks
- Handle errors gracefully
- Never expose sensitive data

#### 5. Testing Requirements

- Write tests for new features
- Ensure existing tests pass
- Run full test suite before committing

#### 6. Code Quality Checklist

- [ ] Code follows project conventions
- [ ] No unused imports or variables
- [ ] Error handling is appropriate
- [ ] Comments explain "why", not "what"
- [ ] Tests are included
- [ ] No security vulnerabilities
- [ ] Documentation is updated

#### 7. Git Practices

- Work on feature branches starting with `claude/`
- Commit with clear, conventional messages
- Push regularly to remote
- Create PRs when features are complete

#### 8. Communication

- Be concise and clear
- Use markdown for formatting
- Reference file paths with line numbers: `src/file.ts:42`
- Ask for clarification when requirements are unclear

#### 9. Tool Usage Priority

1. Use specialized tools (Read, Edit, Write) over bash
2. Use parallel tool calls when operations are independent
3. Use Task tool for complex, multi-step operations
4. Use Explore agent for codebase exploration

#### 10. Common Pitfalls to Avoid

- Don't commit secrets or API keys (especially `.env`)
- Don't push directly to main/master
- Don't skip tests "to save time"
- Don't modify code without understanding it
- Don't add unnecessary dependencies (check pub.dev scores)
- Don't break existing functionality
- Don't forget `const` constructors (performance impact)
- Don't use `dynamic` unless absolutely necessary
- Don't ignore null safety warnings
- Don't hardcode strings (use localization keys)

#### 11. Flutter-Specific Guidelines

**Widget Best Practices:**
- Extract widgets when they exceed ~100 lines
- Use `const` constructors whenever possible
- Prefer `StatelessWidget` unless state is required
- Keep widget tree shallow to improve performance
- Use `ListView.builder` for long lists, not `ListView`

**Performance:**
- Avoid rebuilds: Use proper state management
- Use `const` widgets to prevent unnecessary rebuilds
- Implement lazy loading for images and lists
- Cache network images with `cached_network_image`
- Profile app performance before optimizing

**Async Operations:**
- Always handle loading and error states in UI
- Use `FutureProvider` or `StreamProvider` for async data
- Don't block UI thread with heavy computations
- Use isolates for CPU-intensive tasks

**Navigation:**
- Use `go_router` or Navigator 2.0 for complex routing
- Implement deep linking for better UX
- Handle back button properly (especially Android)

**Code Organization:**
- Follow feature-first structure (`features/` directory)
- Separate concerns: data, domain, presentation layers
- Keep business logic out of widgets
- Use services for external API calls

#### 12. Supabase-Specific Guidelines

**Database Operations:**
- Always use RLS policies - never trust client-side checks
- Test RLS policies thoroughly
- Use transactions for multi-step operations
- Implement proper indexes for frequently queried fields
- Handle offline scenarios gracefully

**Authentication:**
- Use Supabase Auth, don't roll your own
- Handle session refresh automatically
- Implement proper logout (clear local data)
- Show appropriate errors for auth failures

**Real-time Features:**
- Use Supabase Realtime for live updates (friend activity, etc.)
- Unsubscribe from channels when not needed
- Handle connection drops gracefully

**Best Practices:**
- Initialize Supabase client once (singleton pattern)
- Use environment variables for URL and keys
- Never use `service_role` key in client code
- Implement retry logic for network failures

#### 13. TMDB API Guidelines

**API Usage:**
- Cache responses to reduce API calls
- Respect rate limits (40 requests per 10 seconds)
- Store frequently accessed data locally
- Handle API errors gracefully (show cached data)
- Use image CDN URLs from TMDB, don't download and store

**Data Handling:**
- Parse only needed fields from API responses
- Transform TMDB data to app-specific models
- Handle missing data (nullable fields)
- Implement search debouncing (wait for user to stop typing)

**Example:**
```dart
// Debounce search
Timer? _debounce;

void onSearchChanged(String query) {
  _debounce?.cancel();
  _debounce = Timer(Duration(milliseconds: 500), () {
    performSearch(query);
  });
}

@override
void dispose() {
  _debounce?.cancel();
  super.dispose();
}
```

---

## Deployment & Publishing

### Pre-Launch Checklist

#### Code & Testing
- [ ] All features implemented and tested
- [ ] Unit tests passing (70%+ coverage)
- [ ] Integration tests passing
- [ ] No console errors or warnings
- [ ] Performance tested on low-end devices
- [ ] Memory leaks checked
- [ ] Network error handling tested

#### Design & UX
- [ ] App icon created (all sizes)
- [ ] Splash screen implemented
- [ ] Adaptive icons (Android)
- [ ] Dark mode support (if applicable)
- [ ] Loading states for all async operations
- [ ] Error states with retry functionality
- [ ] Empty states designed

#### Security & Compliance
- [ ] All API keys in environment variables
- [ ] RLS policies implemented and tested
- [ ] Privacy policy created and linked
- [ ] Terms of service created
- [ ] Data deletion flow implemented
- [ ] Permissions properly requested with context

#### Platform-Specific

**iOS Requirements:**
- [ ] Bundle ID configured (`com.serietvmaster.app`)
- [ ] App icons generated (AppIcon.appiconset)
- [ ] Launch screen configured
- [ ] Info.plist permissions configured
- [ ] Apple Developer account ($99/year)
- [ ] Certificates and provisioning profiles
- [ ] TestFlight beta testing completed
- [ ] App Store screenshots (6.5", 5.5" displays)
- [ ] App Store description and keywords

**Android Requirements:**
- [ ] Package name configured (`com.serietvmaster.app`)
- [ ] App icons generated (mipmap folders)
- [ ] Adaptive icon configured
- [ ] AndroidManifest permissions
- [ ] Signing key generated and stored securely
- [ ] Google Play Developer account ($25 one-time)
- [ ] Internal testing track completed
- [ ] Play Store screenshots (phone, tablet)
- [ ] Play Store listing complete
- [ ] Content rating questionnaire

### iOS Deployment Steps

```bash
# 1. Update version and build number in pubspec.yaml
version: 1.0.0+1

# 2. Build iOS release
flutter build ios --release

# 3. Open Xcode
open ios/Runner.xcworkspace

# 4. In Xcode:
# - Select 'Any iOS Device' as target
# - Product → Archive
# - Wait for archive to complete
# - Click 'Distribute App'
# - Select 'App Store Connect'
# - Follow wizard to upload

# 5. In App Store Connect:
# - Create new app
# - Fill in metadata
# - Add screenshots
# - Submit for review

# Alternative: Use Fastlane
# Install: gem install fastlane
# Setup: cd ios && fastlane init
# Deploy: fastlane beta  # TestFlight
# Deploy: fastlane release  # App Store
```

### Android Deployment Steps

```bash
# 1. Generate signing key (first time only)
keytool -genkey -v -keystore ~/upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload

# 2. Configure signing in android/key.properties
storePassword=<password>
keyPassword=<password>
keyAlias=upload
storeFile=<path-to-keystore>

# 3. Update android/app/build.gradle
# (Add signingConfigs and reference in buildTypes)

# 4. Update version in pubspec.yaml
version: 1.0.0+1

# 5. Build App Bundle (recommended)
flutter build appbundle --release

# 6. Upload to Google Play Console
# - Create new app
# - Production → Create new release
# - Upload build/app/outputs/bundle/release/app-release.aab
# - Fill in release notes
# - Review and rollout

# Alternative: Build APK
flutter build apk --release --split-per-abi
```

### Continuous Deployment (GitHub Actions)

Create `.github/workflows/deploy.yml`:

```yaml
name: Build and Deploy

on:
  push:
    tags:
      - 'v*'

jobs:
  build-ios:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
      - run: flutter pub get
      - run: flutter test
      - run: flutter build ios --release --no-codesign
      # Add Fastlane steps for signing and upload

  build-android:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-java@v3
        with:
          distribution: 'zulu'
          java-version: '17'
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.x'
      - run: flutter pub get
      - run: flutter test
      - run: flutter build appbundle --release
      # Add signing and upload to Play Store
```

### Version Management

Follow semantic versioning: `MAJOR.MINOR.PATCH+BUILD`

```yaml
# pubspec.yaml
version: 1.2.3+45
# 1 = Major version (breaking changes)
# 2 = Minor version (new features)
# 3 = Patch version (bug fixes)
# 45 = Build number (auto-increment)
```

Update version for each release:
- Bug fixes: Increment PATCH (1.0.0 → 1.0.1)
- New features: Increment MINOR (1.0.1 → 1.1.0)
- Breaking changes: Increment MAJOR (1.1.0 → 2.0.0)
- Always increment BUILD number

### Post-Launch Monitoring

- **Analytics**: Track user behavior, feature usage
- **Crash Reporting**: Monitor crashes via Firebase/Sentry
- **Performance**: Check app performance metrics
- **Reviews**: Respond to user reviews
- **Updates**: Plan regular updates (monthly/quarterly)

---

## Project-Specific Conventions

### Database Schema (Supabase PostgreSQL)

```sql
-- Users table (managed by Supabase Auth)
-- Reference: auth.users

-- User profiles
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  display_name TEXT,
  avatar_url TEXT,
  bio TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Watchlist
CREATE TABLE watchlist (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users NOT NULL,
  series_id INTEGER NOT NULL, -- TMDB ID
  series_title TEXT NOT NULL,
  series_poster_path TEXT,
  added_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, series_id)
);

-- Watched series/episodes
CREATE TABLE watched (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users NOT NULL,
  series_id INTEGER NOT NULL,
  season_number INTEGER,
  episode_number INTEGER,
  watched_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, series_id, season_number, episode_number)
);

-- Friendships
CREATE TABLE friendships (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users NOT NULL,
  friend_id UUID REFERENCES auth.users NOT NULL,
  status TEXT CHECK (status IN ('pending', 'accepted', 'blocked')),
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, friend_id)
);

-- Series reviews/ratings (optional)
CREATE TABLE reviews (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users NOT NULL,
  series_id INTEGER NOT NULL,
  rating INTEGER CHECK (rating >= 1 AND rating <= 10),
  review_text TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, series_id)
);

-- Indexes for performance
CREATE INDEX idx_watchlist_user ON watchlist(user_id);
CREATE INDEX idx_watched_user ON watched(user_id);
CREATE INDEX idx_friendships_user ON friendships(user_id);
CREATE INDEX idx_friendships_friend ON friendships(friend_id);
```

### Dart Data Models

```dart
// lib/shared/models/series.dart
class Series {
  final int id;
  final String title;
  final String? overview;
  final String? posterPath;
  final String? backdropPath;
  final double? voteAverage;
  final List<String> genres;
  final String? firstAirDate;
  final String status; // 'Returning Series', 'Ended', etc.

  Series({
    required this.id,
    required this.title,
    this.overview,
    this.posterPath,
    this.backdropPath,
    this.voteAverage,
    this.genres = const [],
    this.firstAirDate,
    required this.status,
  });

  factory Series.fromTMDB(Map<String, dynamic> json) {
    return Series(
      id: json['id'],
      title: json['name'],
      overview: json['overview'],
      posterPath: json['poster_path'],
      backdropPath: json['backdrop_path'],
      voteAverage: json['vote_average']?.toDouble(),
      genres: (json['genres'] as List?)
          ?.map((g) => g['name'] as String)
          .toList() ?? [],
      firstAirDate: json['first_air_date'],
      status: json['status'] ?? 'Unknown',
    );
  }

  String get posterUrl => posterPath != null
      ? 'https://image.tmdb.org/t/p/w500$posterPath'
      : '';
}

// lib/shared/models/watchlist_item.dart
class WatchlistItem {
  final String id;
  final String userId;
  final int seriesId;
  final String seriesTitle;
  final String? seriesPosterPath;
  final DateTime addedAt;

  WatchlistItem({
    required this.id,
    required this.userId,
    required this.seriesId,
    required this.seriesTitle,
    this.seriesPosterPath,
    required this.addedAt,
  });

  factory WatchlistItem.fromJson(Map<String, dynamic> json) {
    return WatchlistItem(
      id: json['id'],
      userId: json['user_id'],
      seriesId: json['series_id'],
      seriesTitle: json['series_title'],
      seriesPosterPath: json['series_poster_path'],
      addedAt: DateTime.parse(json['added_at']),
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'user_id': userId,
      'series_id': seriesId,
      'series_title': seriesTitle,
      'series_poster_path': seriesPosterPath,
    };
  }
}

// lib/shared/models/user_profile.dart
class UserProfile {
  final String id;
  final String username;
  final String? displayName;
  final String? avatarUrl;
  final String? bio;

  UserProfile({
    required this.id,
    required this.username,
    this.displayName,
    this.avatarUrl,
    this.bio,
  });

  factory UserProfile.fromJson(Map<String, dynamic> json) {
    return UserProfile(
      id: json['id'],
      username: json['username'],
      displayName: json['display_name'],
      avatarUrl: json['avatar_url'],
      bio: json['bio'],
    );
  }
}
```

### Service Layer Patterns

```dart
// lib/shared/services/tmdb_service.dart
class TmdbService {
  final String apiKey;
  final Dio _dio;

  TmdbService({required this.apiKey})
      : _dio = Dio(BaseOptions(
          baseUrl: 'https://api.themoviedb.org/3',
          queryParameters: {'api_key': apiKey},
        ));

  Future<List<Series>> searchSeries(String query) async {
    try {
      final response = await _dio.get('/search/tv',
        queryParameters: {'query': query}
      );
      return (response.data['results'] as List)
          .map((json) => Series.fromTMDB(json))
          .toList();
    } catch (e) {
      throw ApiException('Failed to search series: $e');
    }
  }

  Future<Series> getSeriesDetails(int seriesId) async {
    try {
      final response = await _dio.get('/tv/$seriesId');
      return Series.fromTMDB(response.data);
    } catch (e) {
      throw ApiException('Failed to get series details: $e');
    }
  }
}

// lib/shared/services/supabase_service.dart
class WatchlistService {
  final SupabaseClient _supabase;

  WatchlistService(this._supabase);

  Future<List<WatchlistItem>> getUserWatchlist(String userId) async {
    try {
      final response = await _supabase
          .from('watchlist')
          .select()
          .eq('user_id', userId)
          .order('added_at', ascending: false);

      return (response as List)
          .map((json) => WatchlistItem.fromJson(json))
          .toList();
    } catch (e) {
      throw DatabaseException('Failed to fetch watchlist: $e');
    }
  }

  Future<void> addToWatchlist(WatchlistItem item) async {
    try {
      await _supabase.from('watchlist').insert(item.toJson());
    } catch (e) {
      throw DatabaseException('Failed to add to watchlist: $e');
    }
  }

  Future<void> removeFromWatchlist(String itemId) async {
    try {
      await _supabase.from('watchlist').delete().eq('id', itemId);
    } catch (e) {
      throw DatabaseException('Failed to remove from watchlist: $e');
    }
  }
}
```

### State Management Pattern (Riverpod)

```dart
// lib/features/watchlist/providers/watchlist_provider.dart
final watchlistServiceProvider = Provider<WatchlistService>((ref) {
  final supabase = ref.watch(supabaseClientProvider);
  return WatchlistService(supabase);
});

final watchlistProvider = FutureProvider<List<WatchlistItem>>((ref) async {
  final service = ref.watch(watchlistServiceProvider);
  final userId = ref.watch(currentUserIdProvider);
  return service.getUserWatchlist(userId);
});

final addToWatchlistProvider = Provider<Future<void> Function(Series)>((ref) {
  return (Series series) async {
    final service = ref.read(watchlistServiceProvider);
    final userId = ref.read(currentUserIdProvider);

    final item = WatchlistItem(
      id: '', // Generated by database
      userId: userId,
      seriesId: series.id,
      seriesTitle: series.title,
      seriesPosterPath: series.posterPath,
      addedAt: DateTime.now(),
    );

    await service.addToWatchlist(item);
    ref.invalidate(watchlistProvider); // Refresh list
  };
});
```

### UI Patterns

- **Screens**: Full-page views (e.g., `WatchlistScreen`, `SeriesDetailsScreen`)
- **Widgets**: Reusable components (e.g., `SeriesCard`, `LoadingIndicator`)
- **Dialogs**: Modal interactions (e.g., `ConfirmDeleteDialog`)
- **Bottom Sheets**: Contextual actions (e.g., `SeriesOptionsSheet`)

### Error Handling Pattern

```dart
// lib/core/errors/exceptions.dart
class AppException implements Exception {
  final String message;
  final String? code;

  AppException(this.message, [this.code]);

  @override
  String toString() => message;
}

class ApiException extends AppException {
  ApiException(String message, [String? code]) : super(message, code);
}

class DatabaseException extends AppException {
  DatabaseException(String message, [String? code]) : super(message, code);
}

class AuthException extends AppException {
  AuthException(String message, [String? code]) : super(message, code);
}

// Usage in UI
Widget build(BuildContext context) {
  final watchlist = ref.watch(watchlistProvider);

  return watchlist.when(
    data: (items) => WatchlistView(items: items),
    loading: () => LoadingIndicator(),
    error: (error, stack) {
      if (error is ApiException) {
        return ErrorView(message: 'Network error: ${error.message}');
      } else if (error is AuthException) {
        return ErrorView(message: 'Please log in again');
      }
      return ErrorView(message: 'Something went wrong');
    },
  );
}
```

---

## Resources

### Documentation

- **README.md**: Project overview and setup instructions (to be created)
- **ARCHITECTURE.md**: Architecture decisions and patterns (to be created)
- **DEPLOYMENT.md**: Deployment procedures (to be created)
- **This file (CLAUDE.md)**: AI assistant guide

### Official Documentation

**Flutter & Dart:**
- [Flutter Documentation](https://flutter.dev/docs)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Flutter Cookbook](https://flutter.dev/docs/cookbook)
- [Effective Dart](https://dart.dev/guides/language/effective-dart)
- [pub.dev](https://pub.dev) - Package repository

**Supabase:**
- [Supabase Documentation](https://supabase.com/docs)
- [Supabase Flutter Client](https://supabase.com/docs/reference/dart/introduction)
- [Row Level Security Guide](https://supabase.com/docs/guides/auth/row-level-security)
- [Supabase Auth](https://supabase.com/docs/guides/auth)

**TMDB API:**
- [TMDB API Documentation](https://developers.themoviedb.org/3)
- [TMDB API Getting Started](https://www.themoviedb.org/settings/api)
- [TMDB Image Guidelines](https://developers.themoviedb.org/3/getting-started/images)

### State Management

- [Riverpod Documentation](https://riverpod.dev)
- [Provider Package](https://pub.dev/packages/provider)
- [State Management Guide](https://flutter.dev/docs/development/data-and-backend/state-mgmt/intro)

### App Store Resources

**iOS:**
- [App Store Connect](https://appstoreconnect.apple.com)
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [iOS App Distribution Guide](https://developer.apple.com/distribute/)

**Android:**
- [Google Play Console](https://play.google.com/console)
- [Google Play Policies](https://support.google.com/googleplay/android-developer/answer/9898843)
- [Material Design Guidelines](https://material.io/design)
- [Android App Bundle Guide](https://developer.android.com/guide/app-bundle)

### Tools & Utilities

- [Fastlane](https://fastlane.tools) - Automation for app deployment
- [Firebase](https://firebase.google.com) - Analytics, crashlytics, messaging
- [Sentry](https://sentry.io) - Error tracking
- [Codemagic](https://codemagic.io) - CI/CD for Flutter
- [Dart DevTools](https://dart.dev/tools/dart-devtools) - Performance profiling

### Design Resources

- [Flutter Icon Generator](https://pub.dev/packages/flutter_launcher_icons)
- [Splash Screen Generator](https://pub.dev/packages/flutter_native_splash)
- [App Icon Template](https://appicon.co)
- [Material Icons](https://fonts.google.com/icons)
- [Cupertino Icons](https://flutter.github.io/cupertino_icons/)

### Best Practices

- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [Flutter Best Practices](https://flutter.dev/docs/development/tools/formatting)
- [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)

---

## Development Phases

### Phase 1: Foundation (Week 1-2)
- [ ] Set up Flutter project structure
- [ ] Configure Supabase backend
- [ ] Set up TMDB API integration
- [ ] Implement authentication flow
- [ ] Create basic UI theme and navigation

### Phase 2: Core Features (Week 3-4)
- [ ] Series browsing and search
- [ ] Series details screen
- [ ] Watchlist functionality (add/remove)
- [ ] Watch tracking (mark episodes as watched)
- [ ] User profile

### Phase 3: Social Features (Week 5-6)
- [ ] Friend system (add/remove friends)
- [ ] View friends' watchlists
- [ ] Compare watch progress
- [ ] Activity feed (optional)

### Phase 4: Polish & Testing (Week 7-8)
- [ ] UI/UX refinements
- [ ] Performance optimization
- [ ] Comprehensive testing
- [ ] Bug fixes
- [ ] Error handling improvements

### Phase 5: Pre-Launch (Week 9-10)
- [ ] Privacy policy & terms of service
- [ ] App store assets (screenshots, descriptions)
- [ ] Beta testing (TestFlight/Internal Testing)
- [ ] Analytics and crash reporting setup
- [ ] Final security audit

### Phase 6: Launch (Week 11-12)
- [ ] Submit to App Store
- [ ] Submit to Google Play
- [ ] Address review feedback
- [ ] Launch marketing materials
- [ ] Monitor launch metrics

---

## Changelog

### 2026-01-22
- Initial CLAUDE.md created with comprehensive guidelines
- Defined technology stack: Flutter + Supabase + TMDB
- Documented project structure and conventions
- Added security guidelines and best practices
- Included deployment procedures for iOS and Android
- Defined database schema and data models
- Created development phase roadmap

---

## Notes for Future Updates

Keep this document updated as the project evolves:

1. **Update after major features**: Document new patterns and conventions
2. **Update after architecture changes**: Reflect new structure
3. **Add common issues**: Document solutions to recurring problems
4. **Update dependencies**: List new packages and their purposes
5. **Performance optimizations**: Document optimization strategies applied
6. **API changes**: Update if TMDB or Supabase integration changes
7. **Store submission learnings**: Add lessons from app store submission process
8. **User feedback**: Incorporate feedback from beta testing

### When to Update This Document

- After implementing a new major feature
- When establishing a new coding pattern
- After solving a complex bug (document the solution)
- When adding a new dependency (explain why)
- After app store submissions (document the process)
- When refactoring large sections of code
- After performance optimizations

---

## Quick Reference

### Essential Commands
```bash
flutter run                          # Run app
flutter test                         # Run tests
flutter build apk --release         # Build Android
flutter build ios --release         # Build iOS
flutter pub get                     # Install dependencies
flutter clean                       # Clean build artifacts
```

### File Naming Patterns
- Screens: `*_screen.dart` (e.g., `watchlist_screen.dart`)
- Widgets: `*_widget.dart` or descriptive name (e.g., `series_card.dart`)
- Services: `*_service.dart` (e.g., `tmdb_service.dart`)
- Models: `*_model.dart` or just the name (e.g., `series.dart`)
- Providers: `*_provider.dart` (e.g., `watchlist_provider.dart`)

### Common Patterns
- State management: Riverpod providers
- Navigation: go_router or Navigator 2.0
- HTTP: dio package
- Local storage: shared_preferences + flutter_secure_storage
- Image caching: cached_network_image
- Environment variables: flutter_dotenv

---

## Questions or Issues?

For questions about this guide or the project:

1. Check this CLAUDE.md file first
2. Review official documentation (Flutter, Supabase, TMDB)
3. Check `/docs` directory for additional documentation
4. Review closed issues and PRs on GitHub
5. Update this guide when you learn something new

### Getting Help

- **Flutter issues**: [Flutter GitHub](https://github.com/flutter/flutter/issues)
- **Supabase issues**: [Supabase GitHub](https://github.com/supabase/supabase/discussions)
- **TMDB API**: [TMDB Forums](https://www.themoviedb.org/talk)

---

## Final Notes

### Production-Ready Mindset

This is NOT a demo or prototype. Every decision should consider:
- **Scalability**: Will this work with 10,000 users?
- **Performance**: Is this optimized for low-end devices?
- **Security**: Are we protecting user data properly?
- **UX**: Is this intuitive for non-technical users?
- **Maintainability**: Can we easily update this in 6 months?

### Remember

- **Test on real devices**, not just simulators
- **Handle offline scenarios** gracefully
- **Respect user privacy** - be transparent about data usage
- **Monitor app performance** - set up analytics and crash reporting
- **Iterate based on feedback** - listen to beta testers
- **Plan for updates** - apps need regular maintenance

---

**This is a living document.** Keep it updated as the project grows. Good documentation helps everyone, including AI assistants, build better software more efficiently.

**Good luck with the launch! 🚀**
