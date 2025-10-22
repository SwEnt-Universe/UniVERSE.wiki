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
- Use real repos (firestore emulated), ViewModel, and UI together 
- Simulate user flows end-to-end 
- Example: User edits profile, data persists

# B) Test layout
### 1) Setup repository and viewmodel as attributes of the test class and initialize them in a function with the @Before tag
 ### - Note this is the typical private lateinit var for your repository and viewmodel, which you initialise in a @Before fun setUp()
### 2) Each test should setContent itself, no setContent before the tests !! you can make a helper function to set the content if you do it often :)
### 3) about Corroutines, i.e runBlocking, runTests and setDispatchers
 ### - only use runBlocking and runTests
 ### - runBlocking spends real time whereas runTest simulates time
 ### -> runTest depends on time-dependant coroutines, i.e where the `delay`, `withTimeout` or `debounce`calls are used. -> runTest simulates time so you don't have to wait, whereas runBlocking would wait 3 whole seconds if you had a delay(3000) -> slower tests 
### 4) RunWith
### This is an annotation to help Junit decide the right test runner for your test class. 
### Above your test class, if it's an instrumented test (e.g UI) put @RunWith(AndroidJUnit4::class) so that JUnit picks the right runner
### it is mainly for clarity's sake 

# C) Miscellaneous 
### 1) Important: Hardcoded Strings, notably for UI (like error messages or titles etc.), should be defined in res/values/strings.xml
### - Important: This will help clean tests for value comparaisons as the test should get the values from the same place as the screen does
