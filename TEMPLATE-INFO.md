# Activity 03: Todo List Basic - Template Information

## Template Status: COMPLETE ✅

**Generated**: January 2025
**Expo SDK**: 53.0.0
**React Native**: 0.79.5
**Target Course**: M1 - Mobile Apps I Love
**Activity**: Activity 03 - State Management Basics

---

## File Structure Summary

```
activity-03-todo-list-basic/
├── assets/                       # 4 placeholder images
│   ├── adaptive-icon.png
│   ├── favicon.png
│   ├── icon.png
│   └── splash.png
├── components/                   # 3 components (ALL 100% COMPLETE)
│   ├── AddTodoForm.js           # 86 lines - Input + Add button
│   ├── EmptyState.js            # 48 lines - Empty list message
│   └── TodoItem.js              # 110 lines - Checkbox + Text + Delete
├── utils/
│   └── todoHelpers.js           # 36 lines - Helper functions
├── App.js                       # 155 lines - 70% complete (3 TODOs)
├── README.md                    # 12KB - Complete instructions
├── app.json                     # Expo configuration
├── babel.config.js              # Standard Expo babel
├── package.json                 # Minimal dependencies
├── .gitignore                   # Standard ignores
└── TEMPLATE-INFO.md             # This file
```

**Total Files**: 14
**JavaScript Files**: 6
**Code Size**: ~22KB (without node_modules)
**Lines of Code**: 435 lines

---

## Pre-Built Features (70% Complete)

### 1. TodoItem Component ✅ (100% Complete)
**File**: `components/TodoItem.js`
**Lines**: 110

**Features**:
- Animated checkbox (empty → checked with ✓)
- Strikethrough text when completed
- Red delete button (✕) with background
- Touch feedback on all interactions
- Professional styling with shadows and elevation
- Props: `{ todo, onToggle, onDelete }`

**Styling**:
- 24px circular checkbox
- Green (#4CAF50) when completed
- Red (#F44336) delete button
- White card background with shadow
- Proper spacing and padding

### 2. EmptyState Component ✅ (100% Complete)
**File**: `components/EmptyState.js`
**Lines**: 48

**Features**:
- Centered layout (flex)
- Large icon: 📝 (64px)
- Title: "No tasks yet!"
- Subtitle: "Add one to get started"
- Gray color scheme (#757575, #9E9E9E)

**Usage**: Automatically shown by FlatList when `todos.length === 0`

### 3. AddTodoForm Component ✅ (100% Complete)
**File**: `components/AddTodoForm.js`
**Lines**: 86

**Features**:
- TextInput with placeholder "Add a new task..."
- Blue (#2196F3) "Add Task" button
- 48px minimum touch target (accessibility)
- Keyboard handling (returnKeyType="done")
- Auto-blur on submit
- Shadows and elevation
- Platform-specific padding (iOS bottom safe area)

**Props**: `{ value, onChangeText, onSubmit }`

### 4. Helper Functions ✅ (100% Complete)
**File**: `utils/todoHelpers.js`
**Lines**: 36

**Functions**:
1. `generateId()` - Creates unique ID using timestamp + random string
2. `isValidTodoText(text)` - Validates input (not empty after trim)
3. `formatTodoCount(count)` - Formats "X tasks" or "1 task"

### 5. UI Structure ✅ (100% Complete)
**File**: `App.js`
**Lines**: 155 (70% pre-built)

**Pre-Built Elements**:
- SafeAreaView with proper padding
- StatusBar handling (Android/iOS)
- Header with title "My Tasks" and task counter
- FlatList with proper configuration:
  - `keyExtractor` using unique IDs
  - `renderItem` with TodoItem component
  - `ListEmptyComponent` showing EmptyState
  - `contentContainerStyle` for empty centering
- Complete styling system
- `toggleComplete` function (BONUS - shows map() pattern)

---

## Student Work (3 TODOs - 30%)

### TODO #1: Initialize Todos State (10 minutes)
**Location**: `App.js`, line 11
**Difficulty**: Easy

**Task**: Add useState hook for todos array
```javascript
const [todos, setTodos] = useState([]);
```

**Learning Goals**:
- Understand React state basics
- Initialize array state
- Know todo object structure: `{ id, text, completed }`

**Success Check**: App loads without errors, shows empty state

---

### TODO #2: Implement addTodo Function (20 minutes)
**Location**: `App.js`, line 29
**Difficulty**: Medium

**Task**: Create function to add new todo
```javascript
const addTodo = () => {
  if (!inputText.trim()) return;

  const newTodo = {
    id: generateId(),
    text: inputText.trim(),
    completed: false,
  };

  setTodos([...todos, newTodo]);
  setInputText('');
};
```

**Learning Goals**:
- Input validation with .trim()
- Create object with proper structure
- Immutable array update with spread operator
- Clear input after adding

**Success Check**: Can add todos, input clears, empty input rejected

---

### TODO #3: Implement deleteTodo Function (15 minutes)
**Location**: `App.js`, line 56
**Difficulty**: Medium

**Task**: Create function to remove todo by ID
```javascript
const deleteTodo = (id) => {
  setTodos(todos.filter(todo => todo.id !== id));
};
```

**Learning Goals**:
- Use Array.filter() method
- Understand filter condition (keep all EXCEPT deleted)
- Immutable deletion pattern

**Success Check**: Can delete todos, list updates correctly

---

## Dependencies (Minimal)

```json
{
  "expo": "~53.0.0",
  "react": "18.3.1",
  "react-native": "0.79.5",
  "expo-status-bar": "~2.0.0"
}
```

**Total**: 4 dependencies
**External Libraries**: 0 (only React Native core components)

---

## Key Learning Concepts

### 1. Array State Management
- Initialize with `useState([])`
- Never mutate directly (no `.push()`, `.splice()`)
- Always create new array with spread operator

**Patterns**:
```javascript
// Add item
setTodos([...todos, newItem]);

// Remove item
setTodos(todos.filter(item => item.id !== deleteId));

// Update item
setTodos(todos.map(item =>
  item.id === updateId ? { ...item, completed: true } : item
));
```

### 2. Why Immutability Matters
- React uses referential equality to detect changes
- Same array reference = no re-render
- New array reference = triggers re-render
- Direct mutations break React's change detection

### 3. FlatList Best Practices
- Always provide unique `keyExtractor`
- Use `renderItem` with destructured `{ item }`
- `ListEmptyComponent` for empty state
- Proper `contentContainerStyle` for centering

### 4. Input Validation
- Use `.trim()` to remove whitespace
- Check for empty strings before processing
- Guard clauses (early return)

---

## Testing Checklist

### Basic Functionality
- [ ] App loads without errors
- [ ] Empty state shows initially
- [ ] Input field visible at bottom
- [ ] Can type in input field
- [ ] Can add new todo
- [ ] Input clears after adding
- [ ] Empty input rejected (no add)
- [ ] Whitespace-only input rejected
- [ ] Can delete todo with ✕ button
- [ ] Can toggle todo complete
- [ ] Completed todos show strikethrough
- [ ] Task counter updates correctly

### Edge Cases
- [ ] Add 20+ todos - scrolls smoothly
- [ ] Add very long text - wraps properly
- [ ] Delete all todos - empty state appears
- [ ] Rapidly click Add - handles well
- [ ] Add, delete, add again - works correctly

### UI/UX
- [ ] Touch targets are 44px+ (accessibility)
- [ ] Buttons show visual feedback on press
- [ ] Shadows/elevation display correctly
- [ ] Colors match design system
- [ ] Spacing is consistent

---

## Common Student Mistakes (Pre-Addressed)

### Mistake 1: Mutating State Directly
❌ **Wrong**:
```javascript
todos.push(newTodo);
setTodos(todos);
```

✅ **Correct**:
```javascript
setTodos([...todos, newTodo]);
```

**Why**: React won't detect the change because array reference is same

---

### Mistake 2: Not Validating Input
❌ **Wrong**:
```javascript
const addTodo = () => {
  setTodos([...todos, { id: generateId(), text: inputText }]);
};
```

✅ **Correct**:
```javascript
const addTodo = () => {
  if (!inputText.trim()) return;
  setTodos([...todos, { id: generateId(), text: inputText.trim() }]);
};
```

**Why**: Users can submit empty or whitespace-only input

---

### Mistake 3: Wrong Filter Condition
❌ **Wrong**:
```javascript
setTodos(todos.filter(todo => todo.id === id)); // Keeps the one to delete!
```

✅ **Correct**:
```javascript
setTodos(todos.filter(todo => todo.id !== id)); // Excludes the one to delete
```

**Why**: Filter KEEPS items that pass the test, so use `!==` to exclude

---

## Extension Challenges

### Beginner
- Add task counter: "X total, Y completed"
- Add "Clear All" button
- Style completed todos with different color

### Intermediate
- Add edit functionality for existing todos
- Filter view: All / Active / Completed
- Add priority levels (high/medium/low)
- Add task categories

### Advanced
- Persist todos with AsyncStorage (Activity 06)
- Add due dates with date picker
- Drag to reorder todos
- Search/filter todos
- Add animations for add/delete

---

## Installation & Testing

### Setup
```bash
cd activity-03-todo-list-basic
npm install --legacy-peer-deps
npx expo start
```

### Test on Device
1. Install "Expo Go" app on phone
2. Scan QR code from terminal
3. App should load with empty state
4. Input field visible but non-functional (expected)

### Test Completed TODOs
1. Complete TODO #1 - App still shows empty state
2. Complete TODO #2 - Can add todos
3. Complete TODO #3 - Can delete todos
4. Test checkbox - Can toggle complete (pre-built)

---

## Success Criteria

### Template Quality
✅ 70% pre-built and working immediately
✅ 30% student work with clear TODOs
✅ All components fully styled and documented
✅ Professional UI/UX matching mobile standards
✅ Clear inline comments and hints
✅ README with comprehensive instructions
✅ Target size achieved (~22KB)

### Educational Value
✅ Teaches array state management fundamentals
✅ Demonstrates immutability patterns
✅ Shows FlatList rendering best practices
✅ Reinforces component composition
✅ Progressive difficulty (Easy → Medium → Medium)
✅ Prepares for Activity 04 (Camera) and beyond

---

## Version History

**v1.0.0** - January 2025
- Initial template creation
- 70% pre-built, 3 TODOs
- Expo SDK 53, React Native 0.79.5
- Complete styling and documentation

---

## Contact & Support

**Course**: M1 - Mobile Apps I Love
**Activity**: Activity 03 - State Management Basics
**Template Type**: Modular (70/30 split)

**For Issues**:
- Check README.md for troubleshooting
- Review Activity 03 MDX file for detailed explanations
- Consult Concept 03 (State Management Basics)

---

**Template Complete ✅**
Ready for student use and distribution.
