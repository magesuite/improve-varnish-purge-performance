# MageSuite_ImproveVarnishPurgePerformance

## Overview

- Module: `MageSuite_ImproveVarnishPurgePerformance`
- Namespace: `MageSuite\ImproveVarnishPurgePerformance`
- Package: `creativestyle/magesuite-improve-varnish-purge-performance`
- GitLab repo: `magesuite/improve-varnish-purge-performance`
- Project: reusable MageSuite module (from HAAR-2861)
- Depends on (not declared in `etc/module.xml`):
  - `Magento_PageCache`: `Magento\PageCache\Model\Config` (FPC enabled, Varnish type)
  - `Magento_CacheInvalidate`: `Magento\CacheInvalidate\Model\PurgeCache`

## Summary

Reduces Varnish CPU load during cache invalidation by replacing Magento's ban regex `((^|,)tag(,|$))` with the plain substring `,tag,`, and by wrapping every `X-Magento-Tags` response header in leading and trailing commas so that the simpler pattern still matches only whole tags. It applies only when the full page cache is enabled and set to Varnish.

## Features

### 1. Simplified purge pattern and comma-wrapped tags header (HAAR-2861)

- Why: Varnish nodes hit 100% CPU evaluating Magento's alternation regex on every cached object after mass invalidations (bestseller recalculation)
- Entry: `etc/di.xml` (global, no sortOrder):
  - `Plugin/CacheInvalidate/Model/PurgeCache/ModifyPurgeCacheTagPattern.php` before `sendPurgeRequest` on `Magento\CacheInvalidate\Model\PurgeCache`
  - `Plugin/Framework/App/Response/HttpInterface/AddCommasToXMagentoTagsHeader.php` before `setHeader` on `Magento\Framework\App\Response\HttpInterface`
- Logic:
  - purge: each tag pattern `((^|,)X(,|$))` becomes `,X,`; a string is turned into an array; patterns of other shapes pass unchanged
  - header: when FPC is enabled and its type is Varnish, a non-empty `X-Magento-Tags` value gets a leading and trailing comma
- Gotchas:
  - the two plugins only work together: the purge rewrite runs regardless of the FPC type, so any `X-Magento-Tags` set without `setHeader()` on a response implementing `HttpInterface` would no longer be purged
  - pages cached before the module was enabled have tags without the outer commas and are not purged by tag until they expire or the cache is flushed
  - the regex depends on the pattern built in `Magento\CacheInvalidate\Observer\InvalidateVarnishObserver`; if Magento changes it, the rewrite silently stops and the original pattern is sent (still correct, just slower)
  - the purge plugin must return the whole array; returning a single element sent only one tag to Varnish (fixed bug)

## Known inaccuracies

- both plugins lack a `sortOrder`
- no `etc/changelog.xml`, no `README.md`

## Tests

- `Test/Integration/App/Response/HttpInterface/LeadingAndTrailingCommasInHeaderTest.php`: commas added for Varnish FPC, not for built-in FPC, header absent with FPC disabled (docblock annotations)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-improve-varnish-purge-performance/Test/Integration/` (run as in `mgs-cli`)
- Not covered: `ModifyPurgeCacheTagPattern`
