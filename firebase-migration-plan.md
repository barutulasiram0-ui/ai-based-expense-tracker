# Fix Supabase Schema & Firebase Migration Plan

## Task 1: Fix current database issue (Monthly Reconciliation)
The `Reconciliation.tsx` component and `TransactionModal.tsx` are using two fields that seem to be missing from the Supabase database: `is_verified` (boolean) and `source` (text).

The user must run the following SQL command in their Supabase project's SQL Editor to fix it:
```sql
ALTER TABLE transactions 
ADD COLUMN is_verified BOOLEAN DEFAULT true,
ADD COLUMN source TEXT DEFAULT 'manual';
```

## Task 2: Firebase Migration
Transitioning to Firebase involves replacing:
1. `AuthContext.tsx`
2. `lib/supabase.ts` replaced by `lib/firebase.ts`
3. All `supabase.from(...)` queries across the application.

This requires Firebase configuration credentials.
