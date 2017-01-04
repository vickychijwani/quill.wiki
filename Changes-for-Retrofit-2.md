**[Future Studio's Upgrade Guide from 1.9 to 2.x](https://futurestud.io/tutorials/retrofit-2-upgrade-guide-from-1-9)**

## Reasons to move

- Use a [dynamic URL](https://futurestud.io/tutorials/retrofit-2-how-to-use-dynamic-urls-for-requests) for the login page since it lives at the root instead of under `ghost/api/v0.1/`. Current code with Retrofit 1.9 works because Ghost includes the client secret on the 404 page too!

- Ability to use sync/async calls _without changing the interface_. This is important because it means we can use synchronous calls in tests and async in production.

- RxJava support probably helps.


## Notes

- Make the `Authorization` header a parameter rather than blindly adding it to every request (like we do with the `AuthInterceptor` now). There are **lots of advantages** of doing it this way:
  - API usage is clearer - can't forget to attach the auth token
  - Tests are easier to write - no interceptor needed there
  - We won't pass the auth token in requests that don't need it