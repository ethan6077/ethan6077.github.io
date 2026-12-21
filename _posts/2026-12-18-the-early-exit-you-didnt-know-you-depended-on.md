---
layout: post
title: "The Early Exit You Didn't Know You Depended On"
categories: [tech, ai, typescript]
---

AI-written code tends to be correct for the call graph it can see. That's a weaker promise than it sounds.

<!--more-->

I asked an AI assistant to make a small change in one of our TypeScript services. It wrote one line. The line compiled, lint passed, unit and integration tests were green, and the quality gate let it through.

The line was correct. It was also only correct because of a check sitting in a different file, in a different layer, that the line never mentioned. This post is about that kind of code: code that is right in context, and wrong as soon as the context moves.

The examples below are pseudo code. The real thing was TypeScript, and I'll name the TypeScript features where they matter.

## The Task

We have a legacy endpoint that creates a customer along with one or more working relationships. Each relationship carries an email, and we resolve each email to an external identity ID.

The new requirement: when a customer is created through this endpoint, store the customer's own identity ID on the customer record. Use the first resolved ID in the request.

## What the AI Wrote

Inside the use case that creates the customer and its relationships:

```
function createCustomerWithRelationships(customerDetails, relationshipsToCreate):
    customer = createCustomer(
        firstName  = customerDetails.firstName,
        lastName   = customerDetails.lastName,
        owner      = customerDetails.owner,
        identityId = relationshipsToCreate[0].identityId,
        primaryRole = null
    )
    ...
```

Look at `relationshipsToCreate[0].identityId`. It reads fine. It does what the ticket asked. Every check we have said yes.

## The Hidden Assumption

`relationshipsToCreate[0]` only exists because of validation upstream. The HTTP handler parses the request with a Zod schema, and that schema says the relationships array must have at least one item (`.min(1)`). The handler runs before the use case, so by the time we get here the array is never empty.

So the line is correct as long as all of these stay true:

- the handler is the only caller of this use case
- the schema keeps its minimum-length rule
- `relationshipsToCreate` stays a one-to-one map of the request array
- the identity lookup returns an ID for every email

None of that is visible in the function signature, and none of it is visible in the line.

When I asked the AI whether an empty array could reach this code, it went and found the `.min(1)` and told me the path was unreachable. That answer was accurate. It was also the wrong way to reason about the function. It defended the line by pointing at code somewhere else, when the line should have dealt with the case itself.

## What Happens When the Context Moves

Say someone relaxes the schema. Or, more likely, someone reuses the use case from a new caller: a background worker, a backfill script, an internal endpoint. Now an empty list arrives:

```
agencies = findAgenciesByIds([])           // returns []
if count(agencies) != count(requestedIds): // 0 == 0, check passes
    fail("missing agencies")

relationshipsToCreate[0].identityId        // [0] is undefined -> TypeError
```

1. The agency lookup with an empty list returns an empty list, so the "missing agencies" check passes.
2. Indexing the first element throws `TypeError: Cannot read properties of undefined`.
3. The transaction's error handler wraps it as a `DatabaseError`, and the client gets an HTTP 500.

So we get a 500 that blames the database for what is really a programming error. Anyone on call would start by looking in the wrong place.

There's a quieter failure as well. If the identity lookup leaves one email unresolved, `identityId` is `undefined` at runtime while its type still says `string`. Nothing throws. `undefined` goes straight into the insert.

## Why TypeScript Didn't Catch It

The types said this was safe, and the AI believed the types.

- `noUncheckedIndexedAccess` is off in this repo, so `array[0]` has type `T`, not `T | undefined`. The compiler takes it on trust.
- Lookups into a `Record<string, string>` (our email-to-ID map) also come back typed as `string`, even when the key isn't there.

An assistant that reads the surrounding code and the types will see the schema guard, see a non-optional type, and conclude there's nothing to handle. Each of those signals is a reasonable thing to trust. Together they let a fragile assumption through without anyone writing it down.

## The Fix

```
// Legacy requests represent one relationship, so the first resolved
// identity ID is the customer's identity ID.
// Fall back to null (as for pre-backfill customers) rather than fail the create.
identityId = relationshipsToCreate.first()?.identityId ?? null
```

The column is nullable by design, and customers created before the backfill already have null there. A missing identity ID is a valid state for this field, so failing the whole create over it would be wrong. I added unit tests for both cases: an empty list, and an email whose ID didn't resolve.

The important part isn't the `?? null`. It's that the function now decides what a missing value means, instead of borrowing that decision from a schema two layers up.

## Green Tests Don't Prove Independence

Our tests covered every path that exists today. They passed because the handler always sends at least one relationship. The break only shows up when something *around* this function changes, and no test of the current call graph will catch that.

A unit that is only correct in its current context isn't really an independent unit. It's a piece of a larger function that happens to live in a separate file.

## What I Take From This

**Each function protects its own preconditions, or states them in its signature.** If the function needs a non-empty list, say so in the type:

```
function createCustomerWithRelationships(
    customerDetails,
    relationshipsToCreate: NonEmptyList<Relationship>
)
```

In TypeScript that's a tuple type like `[T, ...T[]]`. The caller now has to prove the list is non-empty, and the proof travels with the value. If a type like that is too heavy, use an explicit guard at the top of the function with an error that says what went wrong:

```
if relationshipsToCreate is empty:
    fail(InvalidInput("at least one relationship is required"))
```

Either way, the requirement lives with the code that needs it.

**Decide what a missing value means, and write that down.** Fail, default, or null are all fine answers. A runtime `TypeError` is not an answer, it's the absence of one.

**Ask one question when reviewing AI code:** *Would this line still be correct if this function were called from somewhere else?* It catches a surprising amount. AI assistants are good at reading nearby code, noticing a guard, and quietly relying on it. That question makes the reliance visible.

**Make the compiler do the asking.** Turning on `noUncheckedIndexedAccess` would have flagged `[0].identityId` straight away. A reviewer can miss a line; the AI can talk itself past a line; a type error has to be dealt with.

---

*Based on a real change. The AI's line was correct when it was written. The fix makes it correct when the code around it changes, which is the version that matters six months later.*
