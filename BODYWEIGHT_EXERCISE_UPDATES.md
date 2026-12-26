# Bodyweight Exercise Display Update

## Summary
Expanded bodyweight exercise detection and ensured all UI screens display "Bodyweight" instead of kg for bodyweight exercises throughout the Arcus app.

## Changes Made

### 1. Expanded Bodyweight Exercise Detection Pattern

#### Files Updated:
- `src/app/workout-component/workout-component.ts`
- `src/app/rest-screen-component/rest-screen-component.ts`

#### Added Exercises:
The detection pattern now includes:
- **Push variants**: push-up, pushup, push up
- **Pull variants**: pull-up, pullup, pull up
- **Dips**: dip
- **Chin-ups**: chin-up, chinup, chin up
- **Muscle-ups**: muscle-up, muscleup, muscle up
- **Bodyweight training**: handstand, pistol squat, pistol, planche, l-sit, burpee, jump squat, lunge
- **Generic**: bodyweight, bw

#### Code Changes:
```typescript
get isBodyweightExercise(): boolean {
  const name = this.workout?.name?.toLowerCase() ?? '';
  return name.includes('push-up') || name.includes('pushup') || name.includes('push up')
      || name.includes('pull-up') || name.includes('pullup') || name.includes('pull up')
      || name.includes('dip') || name.includes('chin-up') || name.includes('chinup') || name.includes('chin up')
      || name.includes('muscle-up') || name.includes('muscleup') || name.includes('muscle up')
      || name.includes('handstand') || name.includes('pistol squat') || name.includes('pistol')
      || name.includes('planche') || name.includes('l-sit') || name.includes('l sit')
      || name.includes('burpee') || name.includes('jump squat') || name.includes('lunge')
      || name.includes('bodyweight') || name.includes('bw');
}
```

### 2. Added Helper Method for Exercise Name Checking

#### File: `src/app/workout-component/workout-component.ts`

Added `isBodyweightExerciseName(exerciseName: string)` method to allow checking any exercise name for bodyweight properties (used for next exercise preview).

### 3. Updated Workout Screen Display

#### File: `src/app/workout-component/workout-component.html`

**Completed Sets Section:**
- Changed from `{{ isBodyweightExercise ? 'BW' : set.weight + ' kg' }}` 
- To: `{{ isBodyweightExercise ? 'Bodyweight' : set.weight + ' kg' }}`
- Provides consistent "Bodyweight" label instead of abbreviation

**Current Set Target Display:**
- Already showing: `Target: {{ isBodyweightExercise ? 'Bodyweight' : currentSet.targetWeight + ' kg' }} × {{currentSet.targetReps}} reps`
- No changes needed

**Set Input UI:**
- Already conditionally hides weight input for bodyweight exercises
- Shows "Bodyweight" badge instead
- No changes needed

**Next Set Preview:**
- Added conditional rendering to show "Bodyweight × reps" for bodyweight exercises
- Falls back to "weight kg × reps" for weighted exercises

**Next Exercise Preview:**
- Updated to use new `isBodyweightExerciseName()` helper
- Shows "Bodyweight" instead of kg for next bodyweight exercise
- Format: `X sets · Bodyweight · Tempo Y` for bodyweight
- Format: `X sets · Y kg · Tempo Z` for weighted

### 4. Rest Screen Consistency

#### File: `src/app/rest-screen-component/rest-screen-component.ts`

Updated `isBodyweightNextSet` getter with same expanded detection pattern to match workout screen behavior.

#### File: `src/app/rest-screen-component/rest-screen-component.html`

Already displays correctly:
```html
<ng-container *ngIf="isBodyweightNextSet">
  Bodyweight × {{restData.nextSetReps != null ? restData.nextSetReps : nextSet.targetReps}} reps
</ng-container>
```

## UI Flows Affected

1. **Workout Screen - Completed Sets**: Shows "Bodyweight × reps" for completed bodyweight sets
2. **Workout Screen - Current Set**: Shows "Bodyweight" badge instead of weight input
3. **Workout Screen - Next Set Preview**: Shows "Bodyweight × reps" for next bodyweight set
4. **Workout Screen - Next Exercise Preview**: Shows "Bodyweight" in metadata when next exercise is bodyweight
5. **Rest Screen - Next Set Preview**: Shows "Bodyweight × reps" after rest timer

## Testing Checklist

- [ ] Generate a workout with bodyweight exercises (push-ups, pull-ups, etc.)
- [ ] Verify completed sets show "Bodyweight × reps"
- [ ] Verify current set input shows "Bodyweight" badge
- [ ] Verify next set preview shows "Bodyweight × reps"
- [ ] Verify next exercise preview shows "Bodyweight" in metadata
- [ ] Verify rest screen shows "Bodyweight × reps" for next set
- [ ] Test with mixed workouts (some bodyweight, some weighted)
- [ ] Verify target weight display uses correct format

## Build Status

✅ Angular build successful (warnings about bundle size only)
✅ No TypeScript compilation errors
✅ No template errors

## Notes

- The "kg lifted" metric on the workout complete screen remains unchanged as it represents total volume, which is calculated only from weighted exercises
- Bodyweight exercises don't contribute to volume totals (as they have no weight unit)
- All detection is case-insensitive and supports various naming conventions
