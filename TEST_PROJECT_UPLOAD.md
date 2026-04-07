# Project Upload System - Testing Guide

## ✅ Pre-Installation Checklist

### 1. Install Multer
```bash
cd server
npm install multer
```

### 2. Verify Installation
After installing multer, verify it's in package.json:
```bash
cd server
npm list multer
```

## 🧪 Testing Steps

### Step 1: Start MongoDB
```bash
# Windows
net start MongoDB
# Or use the script
server\start-mongodb.bat
```

### Step 2: Start Backend Server
```bash
cd server
npm start
```

**Expected Output:**
- ✅ Database is Connected!
- 🚀 Server running on port 5000
- ✅ Uploads directory created (check console)

### Step 3: Start Frontend
```bash
npm run dev
```

### Step 4: Test Project Upload (Student)

1. **Login as Student**
   - Go to: http://localhost:3000
   - Login with student credentials

2. **Navigate to Upload Section**
   - Click on "Uploads" in the sidebar

3. **Fill Project Upload Form**
   - Project Name: "Test Project"
   - Description: "This is a test project"
   - Select files (PDF, images, code files, etc.)

4. **Submit Project**
   - Click "Upload Project"
   - Should see success message: "Project uploaded successfully!"

5. **Verify Upload**
   - Check "My Uploaded Projects" section
   - Should see your project listed with "pending" status

### Step 5: Test Teacher View

1. **Login as Teacher**
   - Logout from student account
   - Login with teacher credentials

2. **View Uploaded Projects**
   - Scroll to "Uploaded Projects" section
   - Should see all projects uploaded by students
   - Each project card shows:
     - Project name
     - Student name and email
     - Description
     - Uploaded files with download links
     - Status dropdown

3. **Test Status Update**
   - Change status from dropdown (e.g., "Under Review")
   - Status should update immediately

4. **Test File Download**
   - Click download icon next to any file
   - File should download successfully

## 🔍 Verification Checklist

### Backend Verification

- [ ] Server starts without errors
- [ ] `/health` endpoint returns: `{"status":"Server is running","database":"connected"}`
- [ ] `uploads/` directory is created in `server/` folder
- [ ] MongoDB connection is successful

### API Endpoints Test

Test these endpoints using Postman or browser:

1. **GET /api/projects**
   ```bash
   # Should return all projects (empty array if none)
   curl http://localhost:5000/api/projects
   ```

2. **POST /api/projects** (Test with form data)
   - Use Postman or similar tool
   - Method: POST
   - URL: http://localhost:5000/api/projects
   - Body: form-data
   - Fields:
     - studentId: (valid user ID)
     - studentName: "Test Student"
     - studentEmail: "test@example.com"
     - projectName: "Test Project"
     - description: "Test description"
     - files: (select files)

### Frontend Verification

- [ ] Student can see upload form
- [ ] File selection works
- [ ] Form validation works (required fields)
- [ ] Upload button shows loading state
- [ ] Success message appears after upload
- [ ] "My Uploaded Projects" section shows projects
- [ ] Teacher can see all uploaded projects
- [ ] Status dropdown works
- [ ] File download links work

## 🐛 Common Issues & Solutions

### Issue 1: "Multer is not defined"
**Solution:** Install multer
```bash
cd server
npm install multer
```

### Issue 2: "Cannot find module 'multer'"
**Solution:** 
1. Make sure you're in the `server/` directory
2. Run: `npm install multer`
3. Restart the server

### Issue 3: Files not uploading
**Check:**
- `uploads/` directory exists in `server/` folder
- Check server console for errors
- Verify file size is under 50MB
- Check MongoDB connection

### Issue 4: "Database not connected"
**Solution:**
1. Start MongoDB: `net start MongoDB`
2. Verify MongoDB is running on port 27017
3. Restart the server

### Issue 5: Files not downloading
**Check:**
- Server is running
- File path is correct: `http://localhost:5000/uploads/filename`
- File exists in `server/uploads/` directory

### Issue 6: CORS Errors
**Solution:**
- CORS is already enabled in the backend
- Make sure backend is running on port 5000
- Make sure frontend is running on port 3000 (or configured port)

## 📁 File Structure

After setup, you should have:
```
server/
├── uploads/          # Created automatically
│   └── (uploaded files)
├── models/
│   ├── User.js
│   └── Project.js    # New model
├── Index.js          # Updated with project routes
└── package.json     # Updated with multer dependency
```

## ✅ Success Indicators

When everything is working:
- ✅ Students can upload projects with files
- ✅ Teachers can see all uploaded projects
- ✅ Teachers can download files
- ✅ Teachers can update project status
- ✅ Files are stored in `server/uploads/` directory
- ✅ Project data is saved in MongoDB
- ✅ No console errors in browser or server

## 🚀 Next Steps After Testing

Once everything works:
1. Test with multiple files
2. Test with different file types (PDF, images, code)
3. Test status updates
4. Test with multiple students uploading projects
5. Verify teachers see all projects correctly
