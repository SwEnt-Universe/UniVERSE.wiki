# A) Types of tests
### 1) Unit tests, in testDebug, a lot
 - Test FakeRepository, ViewModel logic
 - Use FakeRepository, no Compose

### 2) UI Tests (Compose) == behaviour testing => no need for firestore, in androidTest, quite some
 - Use FakeRepository + Viewmodel
 - Verify the UI renders correctly
 - test that navigation works

### 3) Integration Tests, in androidTest, multiple
- Use FirestoreRepository + Firestore emulator
- Verify that data creating, reading, updating and deleting (CRUD) works with firebase interactions. NO compose / Ui testing !!
- e.g the UserRepositoryFirestore, EventRepositoryFirestore.

### 4) End-to-End Tests, in androidTest. few tests
- Use real repos (firestore), ViewModel, and UI together 
- Simulate user flows end-to-end 
- Example: User edits profile, data persists

# B) Test layout
### 1) 