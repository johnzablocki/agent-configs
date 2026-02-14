---
name: yarn-build
description: "Run yarn build, detect TypeScript errors, and automatically fix them"
trigger: ["yarn build", "build errors", "typescript errors", "fix build"]
---

# Yarn Build with Auto-Fix Skill

This skill runs the yarn build process, monitors for TypeScript compilation errors, and automatically fixes any errors found.

## Objective

Execute `yarn build` and ensure it completes successfully by automatically resolving any TypeScript errors encountered during compilation.

## Execution Steps

### 1. Initial Build Attempt
- Run `yarn build` in the current working directory
- Capture the full stdout and stderr output
- Check the exit code (0 = success, non-zero = failure)

### 2. Error Detection
If the build fails, parse the output for TypeScript errors. Common patterns:
```
src/file.ts:45:12 - error TS2322: Type 'string' is not assignable to type 'number'
src/file.ts(45,12): error TS2322: Type 'string' is not assignable to type 'number'
ERROR in src/file.ts:45:12
TS2322: Type 'string' is not assignable to type 'number'
```

Extract for each error:
- File path
- Line number
- Column number (if available)
- Error code (e.g., TS2322, TS2345, TS2304)
- Error message

### 3. Error Analysis & Fixing

For each error found, follow this process:

**a) Read the problematic file**
- Use the Read tool to get the file contents
- Focus on the specific line and surrounding context (±10 lines)

**b) Understand the error**
Common TypeScript error categories:
- **TS2322**: Type mismatch (assigned wrong type)
- **TS2345**: Argument type mismatch
- **TS2304**: Cannot find name (missing import or declaration)
- **TS2339**: Property does not exist on type
- **TS2769**: No overload matches this call
- **TS7006**: Parameter implicitly has 'any' type
- **TS2571**: Object is of type 'unknown'
- **TS2531**: Object is possibly 'null' or 'undefined'

**c) Apply the appropriate fix**

| Error Type | Fix Strategy |
|------------|--------------|
| Type mismatch | Add type assertion, fix the type annotation, or convert the value |
| Missing import | Add the missing import statement at the top of the file |
| Missing type | Add type annotation to parameter/variable |
| Property doesn't exist | Check for typos, add property to interface, or use optional chaining |
| Null/undefined | Add null checks, optional chaining (?.), or non-null assertion (!) |
| Any type | Add explicit type annotation |
| Generic constraint | Add proper generic type parameters |

**d) Make the fix**
- Use the Edit tool to fix the specific issue
- Make minimal changes - only fix the type error
- Preserve code style, formatting, and business logic
- Don't refactor unrelated code

### 4. Verify the Fix
- Run `yarn build` again
- Check if the specific error is resolved
- Watch for new errors that may have been introduced

### 5. Iterate
- If new errors appear or old errors persist, repeat steps 2-4
- Continue until build succeeds
- Maximum 10 iterations (if not fixed after 10 attempts, report what was tried)

### 6. Report Results
Provide a summary including:
- ✅ Build status (success/failure)
- 📝 Number of errors fixed
- 🔧 List of files modified
- 📋 Brief description of each fix applied
- ⚠️ Any remaining issues (if build still fails)

## Success Criteria

- `yarn build` exits with code 0
- No TypeScript errors in the build output
- All modified code maintains original functionality
- Types are properly defined and errors are genuinely resolved (not suppressed with `@ts-ignore`)

## Constraints & Best Practices

### DO:
- ✅ Fix only TypeScript type errors
- ✅ Use proper type annotations
- ✅ Add missing imports
- ✅ Preserve existing code style
- ✅ Use type guards for null checks
- ✅ Leverage TypeScript utility types (Partial, Pick, Omit, etc.)
- ✅ Read error messages carefully

### DON'T:
- ❌ Use `@ts-ignore` or `@ts-expect-error` unless absolutely necessary
- ❌ Use `any` type as a quick fix
- ❌ Change business logic or functionality
- ❌ Refactor unrelated code
- ❌ Remove or comment out problematic code
- ❌ Make breaking API changes
- ❌ Suppress errors without understanding them

## Example Error Fixes

### Example 1: Type Mismatch
```typescript
// Error: Type 'string' is not assignable to type 'number'
const age: number = "25";

// Fix:
const age: number = 25;
// or
const age: number = parseInt("25", 10);
```

### Example 2: Missing Type Annotation
```typescript
// Error: Parameter 'user' implicitly has an 'any' type
function greet(user) {
  return `Hello, ${user.name}`;
}

// Fix:
interface User {
  name: string;
}
function greet(user: User) {
  return `Hello, ${user.name}`;
}
```

### Example 3: Possibly Null/Undefined
```typescript
// Error: Object is possibly 'undefined'
function getLength(arr: string[] | undefined) {
  return arr.length;
}

// Fix (Option 1 - Optional chaining):
function getLength(arr: string[] | undefined) {
  return arr?.length ?? 0;
}

// Fix (Option 2 - Type guard):
function getLength(arr: string[] | undefined) {
  if (!arr) return 0;
  return arr.length;
}
```

### Example 4: Missing Import
```typescript
// Error: Cannot find name 'React'
const Component = () => <div>Hello</div>;

// Fix:
import React from 'react';
const Component = () => <div>Hello</div>;
```

## Usage

This skill can be invoked in several ways:

### As a standalone command
```bash
# User says: "Run yarn build and fix any errors"
# Skill activates and runs the full process
```

### After build failures
```bash
# User says: "The build is failing, can you fix it?"
# Skill reads recent error output and applies fixes
```

### As part of a workflow
```bash
# User says: "Make this change and ensure the build passes"
# After making changes, use this skill to verify
```

## File Locations

This skill works in any directory that contains:
- `package.json` with a `build` script
- `yarn.lock` (yarn must be installed)
- TypeScript configuration (`tsconfig.json`)

## Dependencies

- `yarn` must be installed and accessible in PATH
- TypeScript must be configured in the project
- Node.js environment must be available

## Notes

- This skill focuses on **type errors only** - it doesn't fix runtime errors, linting issues, or test failures
- Complex type errors may require human judgment - the skill will report if it cannot auto-fix
- Always review the changes made to ensure they align with your intentions
- For persistent issues, the skill will provide context for manual debugging
