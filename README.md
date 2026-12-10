# i18nextPhraseBackend - Phrase Strings backend for i18next

## Description

This small library implements an example [backend](https://www.i18next.com/overview/plugins-and-utils#backends) for [`i18next`](https://www.i18next.com/) which retrieves the translations from Phrase OTA releases. The distribution should be created for `i18next` platform.

## Usage

A demo project can be found at https://github.com/phrase/ota-web-demo

### Basic usage

```
npm install --save @phrase/i18next-backend
```

```javascript
import i18n from "i18next";
import { I18nextPhraseBackend } from "@phrase/i18next-backend";

i18n
  .use(I18nextPhraseBackend)
  .init({
    fallbackLng: 'en',
    backend: {
      distribution: 'DISTRIBUTION_ID',
      environment: 'YOUR_ENVIRONMENT_SECRET',
      appVersion: '1.0.0',
    }
  });
```

### Options

The backend accepts several options:

* `distribution` (required): The ID of your Phrase Strings OTA distribution
* `environment` (required): The environment token of your Phrase Strings OTA distribution. Different tokens exist for `development` (i.e. beta) and `production` environments
* `appVersion`: You can prevent some OTA releases from being serverd to certain app versions by providing minimum and maximum app version in Phrase Strings
* `cacheExpirationTime`: See [Caching](#caching) below
* `datacenter`: `Datacenter.EU` (default) or `Datacenter.US`. Selects the Phrase OTA datacenter
* `format`: By default this library uses the i18next format, if you use i18next v4 (for the new pluralization resolution strategy), set this to `i18next_4`
* `storage`: Custom async storage implementation (see [React Native](#react-native) below)
* `onError`: Optional `(error, locale) => void` callback invoked whenever loading translations fails (fetch, storage or cache errors), regardless of `debug`. See [Error handling](#error-handling) below

## React Native

`@phrase/i18next-backend` works in React Native when you provide an async storage implementation via the `storage` option. No React Native dependency is bundled. The package accepts any `AsyncStorage`-compatible storage implementation.

```
npm install --save @phrase/i18next-backend @react-native-async-storage/async-storage
```

```javascript
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { I18nextPhraseBackend } from '@phrase/i18next-backend';

i18n
  .use(I18nextPhraseBackend)
  .use(initReactI18next)
  .init({
    fallbackLng: 'en',
    backend: {
      distribution: 'DISTRIBUTION_ID',
      environment: 'YOUR_ENVIRONMENT_SECRET',
      storage: AsyncStorage,
    },
  });
```

Any storage that implements `getItem`, `setItem`, and `clear` returning Promises is accepted (e.g. [react-native-mmkv](https://github.com/mrousavy/react-native-mmkv) with a small adapter).

### react-native-web

For codebases that target both React Native and web via `react-native-web`, no platform-specific wiring is needed — passing `AsyncStorage` works on both targets since `@react-native-async-storage/async-storage` ships a web implementation backed by `localStorage`. Alternatively, omit `storage` entirely and the package auto-detects `localStorage` on the web build.

## Offline fallback

To serve bundled translations when the OTA fetch fails, chain this backend with a local fallback using [`i18next-chained-backend`](https://github.com/i18next/i18next-chained-backend).

```
npm install --save i18next-chained-backend
```

### Web

Use [`i18next-http-backend`](https://github.com/i18next/i18next-http-backend) as the fallback — no manual imports needed, files are loaded by URL:

```
npm install --save i18next-http-backend
```

```javascript
import i18n from 'i18next';
import ChainedBackend from 'i18next-chained-backend';
import HttpBackend from 'i18next-http-backend';
import { I18nextPhraseBackend } from '@phrase/i18next-backend';

i18n
  .use(ChainedBackend)
  .init({
    fallbackLng: 'en',
    backend: {
      backends: [I18nextPhraseBackend, HttpBackend],
      backendOptions: [
        { distribution: 'DISTRIBUTION_ID', environment: 'YOUR_ENVIRONMENT_SECRET' },
        { loadPath: '/locales/{{lng}}/{{ns}}.json' },
      ],
    },
  });
```

### React Native

Use [`i18next-resources-to-backend`](https://github.com/i18next/i18next-resources-to-backend) with a dynamic import — Metro bundles all matching files without manual per-language imports:

```
npm install --save i18next-resources-to-backend
```

```javascript
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import ChainedBackend from 'i18next-chained-backend';
import resourcesToBackend from 'i18next-resources-to-backend';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { I18nextPhraseBackend } from '@phrase/i18next-backend';

i18n
  .use(ChainedBackend)
  .use(initReactI18next)
  .init({
    fallbackLng: 'en',
    backend: {
      backends: [
        I18nextPhraseBackend,
        resourcesToBackend((language, namespace) =>
          import(`./locales/${language}/${namespace}.json`)
        ),
      ],
      backendOptions: [
        {
          distribution: 'DISTRIBUTION_ID',
          environment: 'YOUR_ENVIRONMENT_SECRET',
          storage: AsyncStorage,
        },
      ],
    },
  });
```

## Caching

The library is caching translations and won't check for new translations for 5 minutes. This can be configured by setting the `cacheExpirationTime` option in the backend configuration for testing purposes. It's recommended to use at least 5 minutes in production.

```javascript
i18n
  .use(I18nextPhraseBackend)
  .init({
    fallbackLng: 'en',
    backend: {
      distribution: 'DISTRIBUTION_ID',
      environment: 'YOUR_ENVIRONMENT_SECRET',
      appVersion: '1.0.0',
      cacheExpirationTime: 60 * 5, // time in seconds
    }
  });
```

## Error handling

If translations can't be fetched (network error, timeout, 5xx or any other unexpected HTTP status), the backend calls i18next's `read` callback with the error, so i18next emits `failedLoading` and applies its own retry logic. It does **not** resolve with an empty bundle.

* If a previously fetched body is in the cache, it is served as a stale fallback and the refresh is retried on the next read. The error is still reported through `onError`.
* A locale that does not exist (HTTP 404) is a successful, cacheable, empty result and does not produce an error.
* Pass `onError` to log or monitor failures without enabling `debug`:

```javascript
backend: {
  distribution: 'DISTRIBUTION_ID',
  environment: 'YOUR_ENVIRONMENT_SECRET',
  onError: (error, locale) => console.warn(`Phrase OTA failed for ${locale}`, error),
}
```

## Releasing a new version

After merging dependency bumps or other changes that warrant a new release:

1. Bump the `version` field in `package.json` (and run `npm install` so `package-lock.json` picks up the new version) in a PR, e.g. "bump version to x.y.z".
2. Once that PR is merged to `main`, create a [GitHub release](https://github.com/phrase/i18next-phrase-backend/releases/new) with a tag matching the new version (e.g. `1.3.4`, no `v` prefix) targeting `main`.
3. Publishing the release triggers the [`release.yml`](.github/workflows/release.yml) workflow, which runs `npm run build` and `npm publish --provenance --access public` to push the package to npmjs.org.
