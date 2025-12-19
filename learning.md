# Nextjs 15

## Async Request api changes

- like below api would be promisified from now onward
  - cookies
  - headers
  - draftMode
  - params inside layout, page, route, default, generateMetadata, and generateViewport
  - searchParams in page.js

## Form component by nextjs

- which would direct redirect to the page with query params

> rather then direct caching enable it would be stop by default from Nextjs 15

## Server action security

- add unique identifier per action call which would incrementally auto update after build to

## after api support

- suppose if we want to call some analytics after some process or code we can use this api
- link: https://nextjs.org/blog/next-15-1#after-stable

## New navigation hook

1. `onNavigate`
   1. This API can be used to implement transition animations, navigation guards, or analytics tracking that should only run during actual page transitions.
2. `useLinkStatus`
   1. just like `useFormStatus` react hook here we have link state

## Deprecation warning for v16

1. `legacyBehavior` for `next/link`
2. AMP support
3. `next/image`
   1. quality settings
   2. local patterns

---

# Nextjs v16

## Version requirements

- minimum nodejs v20.9+ require
- typescript v5+

## Cache

- caching available for all type like actions, component, etc
- `unstable_cache` is still unstable
- revalidateTag // swr - state-while-revalidate

  - with single argument would be deprecated soon
  - we should use with 2 arguments
    - name or identifier
    - cache life profile `max` | `hours` | `days`

- `updateTag` // -- read-your-writes
  - also support cache life profile to
- `refresh`
  - if we found like data is not getting updated then we can use this api

## Cache Components

## `proxy.ts` formerly `middleware.ts`

## Common layout deduplicate while prefetching over link

## Partial Pre Render fully available

## React 19.2 add below support library

- ViewTransition
- useEffectEvent
- Activity
