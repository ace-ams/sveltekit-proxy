# SvelteKit Proxy

A simple way to proxy paths from SvelteKit to a different server.

> **Moved from `@born05/sveltekit-proxy`.** Version 1.2.0 and later are published as `@ace-ams/sveltekit-proxy`. To migrate, replace the package name in `package.json` and the import path; the API is unchanged.
>
> ```
> npm uninstall @born05/sveltekit-proxy && npm i -D @ace-ams/sveltekit-proxy
> ```

Install:

```
npm i -D @ace-ams/sveltekit-proxy
```

Example usage:

```ts
import { sequence } from '@sveltejs/kit/hooks';
import type { Handle } from '@sveltejs/kit';
import { proxyHandle } from '@ace-ams/sveltekit-proxy';

const svelteHandle: Handle = async ({ event, resolve }) => {
  const response = await resolve(event);

  return response;
};

export const handle = sequence(
  proxyHandle({
    '^/robots.txt': 'http://different-server.example.com',
    '^/(nl|en)/sitemap.(xml|xsl)': 'http://different-server.example.com',
    '^/(nl|en)/sitemaps-.*': 'http://different-server.example.com',
  }),
  svelteHandle,
);
```
