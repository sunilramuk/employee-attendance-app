# Employee Attendance Tracker

## Overview
A comprehensive Employee Attendance Tracking system with QR Code scanning functionality, built with React Native (Expo) and Supabase backend.

## Features
- 📱 Cross-platform (iOS, Android, Web)
- 🔐 Secure authentication with Supabase
- 📸 QR Code scanning for quick attendance marking
- 👥 Employee management
- 📊 Attendance tracking and history
- 📅 Leave management system
- 📢 Event/announcement management
- 📈 Real-time data synchronization

## Tech Stack
- **Frontend**: React Native with Expo
- **Backend**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **Storage**: Supabase Storage
- **Real-time**: Supabase Realtime

## Database Schema

### Tables
1. **employees** - Employee information
2. **attendance** - Attendance records
3. **leaves** - Leave applications
4. **events** - Company events/announcements

## Setup Instructions

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn
- Expo CLI
- Supabase account

### Backend Setup (Supabase)

1. **Create Supabase Project**
   - Go to [https://supabase.com](https://supabase.com)
   - Create a new project: `employee-attendance-tracker`
   - Note your Project URL and anon key

2. **Run Database Setup**
   - Go to SQL Editor in Supabase Dashboard
   - Run the database schema (see `database_schema.sql`)
   - This creates tables, RLS policies, and indexes

3. **Configure Authentication**
   - Go to Authentication → Providers
   - Enable Email provider
   - Disable "Confirm email" for testing (re-enable for production)

### Frontend Setup

#### Option 1: Test on Expo Go (Recommended)

1. **Install Expo Go App**
   - iOS: [App Store](https://apps.apple.com/app/expo-go/id982107779)
   - Android: [Play Store](https://play.google.com/store/apps/details?id=host.exp.exponent)

2. **Clone and Setup**
   ```bash
   git clone https://github.com/sunilramuk/employee-attendance-app.git
   cd employee-attendance-app
   npm install
   ```

3. **Configure Environment**
   Create `app.config.js` with your Supabase credentials:
   ```javascript
   export default {
     expo: {
       name: "Employee Attendance",
       slug: "employee-attendance",
       extra: {
         supabaseUrl: "YOUR_SUPABASE_URL",
         supabaseAnonKey: "YOUR_SUPABASE_ANON_KEY"
       }
     }
   };
   ```

4. **Start Development Server**
   ```bash
   npx expo start
   ```

5. **Scan QR Code**
   - Scan the QR code with Expo Go app
   - App will load on your device

#### Option 2: Expo Snack (Browser Testing)

Visit: [https://snack.expo.dev/](https://snack.expo.dev/)
- Paste the complete code
- Update Supabase credentials
- Note: Web preview has CORS limitations, use Expo Go for full functionality

### Creating Test Data

1. **Create Test User**
   - Go to Supabase → Authentication → Users
   - Add user: test@example.com / test123456

2. **Add Test Employees**
   ```sql
   INSERT INTO employees (name, email, department, employee_id, qr_code) VALUES
   ('John Doe', 'john@example.com', 'Engineering', 'EMP001', 'QR001'),
   ('Jane Smith', 'jane@example.com', 'HR', 'EMP002', 'QR002');
   ```

## Testing the App

### Login Credentials
- Email: test@example.com
- Password: test123456

### Test Workflow
1. **Login** - Use test credentials
2. **Dashboard** - View employee list and statistics
3. **Scan QR** - Mark attendance by scanning QR code
4. **View Attendance** - Check attendance history
5. **Apply Leave** - Submit leave applications
6. **View Events** - Check company announcements

## Deployment Options

### Option 1: EAS Build (Recommended for Production)

```bash
# Install EAS CLI
npm install -g eas-cli

# Login to Expo
eas login

# Configure EAS
eas build:configure

# Build for Android
eas build --platform android

# Build for iOS (requires Apple Developer account)
eas build --platform ios
```

### Option 2: Expo Publish

```bash
# Publish to Expo
eas update
```

### Option 3: Build APK Locally

```bash
# For Android
eas build --platform android --local
```

## Project Structure

```
employee-attendance-app/
├── App.js                 # Main application file
├── package.json           # Dependencies
├── app.config.js          # Expo configuration
├── README.md             # This file
└── database_schema.sql    # Database setup script
```

## API Endpoints (Supabase)

- **Authentication**: `supabase.auth.signInWithPassword()`
- **Employees**: `supabase.from('employees').select()`
- **Attendance**: `supabase.from('attendance').insert()`
- **Leaves**: `supabase.from('leaves').select()`
- **Events**: `supabase.from('events').select()`

## Troubleshooting

### Issue: Login not working in Expo Snack
**Solution**: Use Expo Go app on your phone instead of web preview

### Issue: CORS errors
**Solution**: Supabase already configured for CORS, but web preview in Snack has limitations

### Issue: Camera not working
**Solution**: Use physical device, camera doesn't work in simulators/emulators

### Issue: "Invalid API key"
**Solution**: Double-check Supabase URL and anon key in configuration

## Security Notes

- ⚠️ Never commit Supabase keys to public repositories
- Use environment variables for production
- Enable RLS (Row Level Security) policies in Supabase
- Re-enable email confirmation in production

## Future Enhancements

- [ ] Push notifications for events
- [ ] Biometric authentication
- [ ] Offline mode support
- [ ] Advanced analytics dashboard
- [ ] Export attendance reports (PDF/Excel)
- [ ] Multi-language support
- [ ] Dark mode

## Live Demo

**Expo Snack**: [https://snack.expo.dev/](https://snack.expo.dev/) (Copy complete code)

**Supabase Project**: xldzbzsycoqabqmxjoqu

## Support

For issues and questions:
- Open an issue on GitHub
- Contact: sunilramuk@gmail.com

## License

MIT License - feel free to use for your projects!

---

**Built with ❤️ using React Native & Supabase**
