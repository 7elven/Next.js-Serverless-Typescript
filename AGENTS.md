# Repository guidance

## Keep intact

This is a Yarn-managed Next.js Pages Router and TypeScript starter. Keep existing routes, the shared layout, and the Serverless entry point compatible unless the task explicitly changes them.

## Verify changes

Run `yarn build` for code changes; use `yarn dev` to check the affected route and shared navigation in a browser. A local build is not proof of a cloud deployment. Do not run Serverless deploy as validation.

## Finish the task

State the intended result, scope and acceptance check before changing behavior. Use the smallest diff that satisfies the check. If one approach is blocked, try an in-scope alternative and report exactly what remains unverified. Use long runs only with a measurable finish line and a time limit.
