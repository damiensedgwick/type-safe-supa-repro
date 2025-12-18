# TanStack Start - Type Safe Supabase Repro

To replicate this repro you will need to create a supabase project and to update
the two env variables:

```
SUPABASE_URL="pleaseChangeMe"
SUPABASE_ANON_KEY="pleaseChangeMe"
```

Once you have done that, create a new table called `test` and add a single column
to it called `my_column`, set it to text and make it not-nullable.

Generate yourself some types

`pnpm dlx supabase gen types typescript --project-id pleaseChangeMe --schema public > src/utils/types.ts`

Pass `Database` as a generic in `src/utils/supabase.ts` like so

```ts
export function getSupabaseServerClient() {
  return createServerClient<Database>();
  //... rest of code
}
```

This should now give us type inference and safety when using our supabase client
however this is not the case. If you now navigate to to `src/routes/_authed.tsx`
you will see that the insert statement is giving off the following error:

```bash
No overload matches this call.
  Overload 1 of 2, '(values: never, options?: { count?: "exact" | "planned" | "estimated" | undefined; } | undefined): PostgrestFilterBuilder<{ PostgrestVersion: "14.1"; }, never, never, null, "test", never, "POST">', gave the following error.
    Argument of type '{ my_column: string; }' is not assignable to parameter of type 'never'.
  Overload 2 of 2, '(values: never[], options?: { count?: "exact" | "planned" | "estimated" | undefined; defaultToNull?: boolean | undefined; } | undefined): PostgrestFilterBuilder<{ PostgrestVersion: "14.1"; }, never, never, null, "test", never, "POST">', gave the following error.
    Object literal may only specify known properties, and 'my_column' does not exist in type 'never[]'.ts(2769)
```

Why are the types failing 🤔
