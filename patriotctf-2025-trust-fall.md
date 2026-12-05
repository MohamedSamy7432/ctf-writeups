# PatriotCTF 2025 — Trust Fall Web Challenge Write-Up

Hi everybody, this is 0xScorpioN.

## Overview

Trust Fall is a web challenge that appears simple on the surface but hides a critical authorization flaw. The website provides a read-only product catalog and a protected `/admin` console.

Find the flag by exploiting an authorization misconfiguration that leads to an IDOR.

## 1. Logging in

The challenge provides valid user credentials. After logging in, the application displays a product.

Trying the admin console returns:

```
Unauthorized: admin console restricted to leadership.
```

Submitting a login request, the server returns a session cookie.

Trying to access `/flag` after login: `/flag` is not where the flag is located.

## 2. Checking the `/admin` console

Trying to access `/admin` with the token used by the front-end:

```
Authorization: Bearer trustfall-readonly
```

Server response:

```
403 Unauthorized: admin console restricted to leadership
```

This confirms the token is strictly read-only.

## 3. Discovering hidden API endpoints

Inspecting the front-end JavaScript `app.js` shows API calls like:

```
/api/products
/api/products/<sku>
```

The product responses include fields such as:

```
Updated by: User 2
```

This strongly suggests user objects exist, likely under `/api/users/<id>`.

## 4. Enumerating user IDs — IDOR discovery

Testing user objects directly, the read-only token allows reading user objects directly, which is a red flag.

## 5. Trying common privileged IDs

So I tested:

```
/api/users/0
```

The flag was exposed directly in the root user object.

## Root cause

The server blocks access to `/api/users`, but allows direct access to `/api/users/<id>` without permission verification. The read-only token was sufficient to retrieve sensitive data.

## Conclusion

By examining the API closely and enumerating user IDs, it was possible to access the superuser (root) account and retrieve the flag, even with a read-only token.

See you in the next one!
