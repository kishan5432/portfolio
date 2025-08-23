# Client-Server Integration Guide

This guide covers the complete integration between the React client and Node.js server using TanStack Query, environment configuration, and optimistic updates.

## 🔧 Environment Configuration

### Client Configuration

Create `apps/client/.env`:

```bash
VITE_API_URL=http://localhost:5000/api/v1
VITE_DEV_MODE=true
```

### Server Configuration

Create `apps/server/.env`:

```bash
# Database
MONGODB_URI=mongodb://localhost:27017/portfolio

# Server
PORT=5000
NODE_ENV=development
CLIENT_ORIGIN=http://localhost:3000

# Authentication
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=7d

# Cloudinary
CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret

# Security
BCRYPT_ROUNDS=12
LOG_LEVEL=info
```

## 📡 API Client Features

### Environment-Based Configuration

```typescript
class ApiClient {
  private baseURL =
    import.meta.env.VITE_API_URL || 'http://localhost:5000/api/v1';
}
```

### Authentication Methods

- `login(credentials)` - User authentication
- `logout()` - Clear auth token and logout
- `verifyToken()` - Validate current token
- `refreshToken()` - Refresh expired tokens

### File Upload Support

- `uploadFile(file, folder)` - Single file upload
- `uploadFiles(files, folder)` - Multiple file upload
- `deleteFile(publicId)` - Delete uploaded file

## 🔄 React Query Hooks

### Data Fetching Hooks

```typescript
// Portfolio Data
const { data: projects } = useProjects();
const { data: certificates } = useCertificates();
const { data: timeline } = useTimelineItems();
const { data: skills } = useSkills();

// Admin Data
const { data: messages } = useContactMessages();
```

### Mutation Hooks with Optimistic Updates

```typescript
// Projects
const createProject = useCreateProject();
const updateProject = useUpdateProject();
const deleteProject = useDeleteProject();
const reorderProjects = useReorderProjects();

// Contact Messages
const createMessage = useCreateContactMessage();
const markAsRead = useMarkMessageAsRead();
const deleteMessage = useDeleteContactMessage();

// Authentication
const login = useLogin();
const logout = useLogout();
const verifyToken = useVerifyToken();
```

## ⚡ Optimistic Updates

### Project Creation

```typescript
export function useCreateProject() {
  return useMutation({
    mutationFn: data => apiClient.post('/projects', data),
    onMutate: async newProject => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: queryKeys.projects });

      // Snapshot previous value
      const previousProjects = queryClient.getQueryData(queryKeys.projects);

      // Optimistically update
      queryClient.setQueryData(queryKeys.projects, old => {
        const optimisticProject = {
          _id: `temp-${Date.now()}`,
          ...newProject,
          createdAt: new Date().toISOString(),
        };
        return { ...old, data: [...old.data, optimisticProject] };
      });

      return { previousProjects };
    },
    onError: (err, newProject, context) => {
      // Rollback on error
      if (context?.previousProjects) {
        queryClient.setQueryData(queryKeys.projects, context.previousProjects);
      }
    },
    onSettled: () => {
      // Always refetch after error or success
      queryClient.invalidateQueries({ queryKey: queryKeys.projects });
    },
  });
}
```

### Contact Message with Real-time UI Updates

```typescript
export function useCreateContactMessage() {
  return useMutation({
    mutationFn: data => apiClient.post('/contact', data),
    onMutate: async newMessage => {
      // Immediately show message in UI
      const optimisticMessage = {
        _id: `temp-${Date.now()}`,
        ...newMessage,
        status: 'unread',
        createdAt: new Date().toISOString(),
      };

      // Update cache optimistically
      queryClient.setQueryData(queryKeys.contactMessages, old => ({
        ...old,
        data: {
          ...old.data,
          messages: [optimisticMessage, ...old.data.messages],
          unreadCount: old.data.unreadCount + 1,
        },
      }));
    },
    // ... error handling and rollback
  });
}
```

## 🔐 Authentication Flow

### Login Process

```typescript
const login = useLogin();

const handleLogin = async credentials => {
  try {
    const result = await login.mutateAsync(credentials);
    // Token automatically stored in localStorage
    // Redirect to admin dashboard
  } catch (error) {
    // Handle login error
  }
};
```

### Token Verification

```typescript
const { data: tokenData, isLoading } = useVerifyToken();
const isAuthenticated = tokenData?.success;

// Use in protected routes
if (isLoading) return <Loading />;
if (!isAuthenticated) return <LoginPage />;
return <AdminDashboard />;
```

## 📁 File Structure

```
apps/
├── client/
│   ├── .env                    # Environment variables
│   ├── env.example            # Environment template
│   ├── src/
│   │   ├── lib/
│   │   │   ├── api.ts         # API client with auth
│   │   │   ├── queries.ts     # TanStack Query hooks
│   │   │   └── schemas.ts     # Type definitions
│   │   └── pages/
│   │       └── ApiTestPage.tsx # Integration test page
│   └── public/content/        # Local JSON fallbacks (optional)
└── server/
    ├── .env                   # Server environment
    ├── env.example           # Server template
    └── src/
        ├── routes/           # API endpoints
        ├── models/           # MongoDB schemas
        └── middleware/       # Auth & validation
```

## 🧪 Testing the Integration

### Start Both Services

```bash
# Terminal 1 - Start server
cd apps/server
npm run dev

# Terminal 2 - Start client
cd apps/client
npm run dev
```

### Test Page

Visit `http://localhost:3000/api-test` to see:

- ✅ API connection status for all endpoints
- 🔄 Real-time optimistic updates
- 🔐 Authentication flow testing
- 📝 Contact form with instant feedback

### Expected Behavior

1. **Server Running**: All sections show green checkmarks with data
2. **Server Offline**: Red error messages with helpful descriptions
3. **Authentication**: Login/logout flow with token persistence
4. **Optimistic Updates**: UI updates instantly, rollback on errors

## 🚀 Production Deployment

### Environment Variables

```bash
# Client
VITE_API_URL=https://your-api-domain.com/api/v1

# Server
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/portfolio
JWT_SECRET=super-secure-random-string-256-bits
CLIENT_ORIGIN=https://your-frontend-domain.com
```

### Build Commands

```bash
# Build client
cd apps/client && npm run build

# Start server
cd apps/server && npm start
```

## 🎯 Key Benefits

1. **Type Safety**: Full TypeScript integration with shared types
2. **Real-time UX**: Optimistic updates for instant feedback
3. **Error Resilience**: Automatic rollback on failed operations
4. **Caching**: Smart invalidation and background refetching
5. **Authentication**: Secure JWT flow with token persistence
6. **File Uploads**: Cloudinary integration for media management

## 🔍 Debugging Tips

### Common Issues

1. **CORS Errors**: Check `CLIENT_ORIGIN` in server `.env`
2. **Auth Failures**: Verify `JWT_SECRET` matches between deployments
3. **Upload Issues**: Confirm Cloudinary credentials
4. **Connection Refused**: Ensure server is running on correct port

### Development Tools

- React Query DevTools for cache inspection
- Network tab for API call monitoring
- Server logs for backend debugging
