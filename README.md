# Whats360 plugins — public index

Public information about the Whats360 plugin family: WhatsApp order alerts and notifications for the platforms we support, all sending from your own Whats360 account.

This repository holds no plugin code. It is an index: where each plugin lives, which platform it targets, and which version is tagged in its repository.

**Website:** https://whats360.live · **API documentation:** https://github.com/whats360-api/whats360-api-docs · **Contact:** +20 103 074 1766

## Order alert plugins

| Plugin | Platform | Repository | Latest tag | Status |
|---|---|---|---|---|
| Whats360 Order Alerts | Drupal 11.5+ with Drupal Commerce 3.x | [whats360-drupal-plugin](https://github.com/whats360-api/whats360-drupal-plugin) | 1.0.0 | Project page on drupal.org: https://www.drupal.org/project/whats360_order_alerts · release 1.0.0: https://www.drupal.org/project/whats360_order_alerts/releases/1.0.0 · Packagist: https://packagist.org/packages/whats360/whats360-order-alerts · guides: https://github.com/whats360-api/whats360-drupal-plugin/tree/main/docs · **the 1.0.0 package published on drupal.org is being repackaged (files nested one level too deep); use the GitHub tag or Packagist until 1.0.1 is out** |
| Whats360 Order Alerts for HikaShop | Joomla 5 and 6 (HikaShop) | [whats360-joomla-plugin](https://github.com/whats360-api/whats360-joomla-plugin) | v1.6.0-rc2 | Source available on GitHub |
| Whats360 Order Alerts for JoomShopping | Joomla 5 and 6 (JoomShopping) | [whats360-joomshopping-plugin](https://github.com/whats360-api/whats360-joomshopping-plugin) | v1.0.0 | Source available on GitHub |
| Whats360 Order Alerts for VirtueMart | Joomla 5 (VirtueMart) | [whats360-virtuemart-plugin](https://github.com/whats360-api/whats360-virtuemart-plugin) | v1.0.2 | Source available on GitHub |
| Whats360 Order Alerts for Phoca Cart | Joomla 6 (Phoca Cart) | [whats360-phocacart-plugin](https://github.com/whats360-api/whats360-phocacart-plugin) | v1.0.0 | Source available on GitHub |
| Whats360 Order Alerts for J2Commerce | Joomla 6 (J2Commerce) | [whats360-j2commerce-plugin](https://github.com/whats360-api/whats360-j2commerce-plugin) | v1.0.1 | Source available on GitHub |
| Whats360 Notifications | WordPress and WooCommerce | [whats360-wordpress-plugin](https://github.com/whats360-api/whats360-wordpress-plugin) | v1.1.10 | Source available on GitHub |
| Notivane Order Alerts | WordPress (legacy archive) | [notivane-order-alerts](https://github.com/whats360-api/notivane-order-alerts) | none | Archive and update feed for the 1.5.x line |
| Whats360 for viaSocket | viaSocket automation | [whats360-viasocket-plugin](https://github.com/whats360-api/whats360-viasocket-plugin) | none | Source available on GitHub |
| Whats360 for IFTTT | IFTTT automation | [whats360-ifttt-service](https://github.com/whats360-api/whats360-ifttt-service) | v1.0.0 | IFTTT service page: https://ifttt.ai/services/whats360 (submitted, under review) · Live docs: https://w360oct.alwaysdata.net/ifttt-staging/docs · PDF guide: https://github.com/whats360-api/whats360-ifttt-service/blob/main/docs/ar/whats360-ifttt-guide-ar.pdf |

## What every order alert plugin does

- Sends a WhatsApp message from your own Whats360 account when an order is placed, paid, shipped, delivered, cancelled, refunded or fails.
- Templates per event and per language, with placeholders such as the customer name, the order number, the total and the tracking link.
- Sending happens outside the checkout request, with retries and duplicate protection, and every message lands in a log you can filter.
- A sandbox switch blocks every outgoing request, so a staging store never messages a real customer.

## Documentation and SDKs

| Repository | What it holds |
|---|---|
| [whats360-api-docs](https://github.com/whats360-api/whats360-api-docs) | WhatsApp API reference: messages, devices, campaigns, errors |
| [whats360-webhooks](https://github.com/whats360-api/whats360-webhooks) | Webhook events, payload fields and integration recipes |
| [whats360-platform-docs](https://github.com/whats360-api/whats360-platform-docs) | Dashboard guides: inbox, team, campaigns, bots, CRM |
| [whats360-php-sdk](https://github.com/whats360-api/whats360-php-sdk) | PHP client for the API |
| [whats360-nodejs-sdk](https://github.com/whats360-api/whats360-nodejs-sdk) | Node.js client for the API |
| [whats360-postman-collection](https://github.com/whats360-api/whats360-postman-collection) | Postman collection and environment template |
| [whats360-email-api](https://github.com/whats360-api/whats360-email-api) | Email Send API documentation |
| [whats360-vcash-api](https://github.com/whats360-api/whats360-vcash-api) | VCash API documentation |

## Notes

- Every plugin here talks to the public Whats360 API only. No plugin bundles a token, a password or a webhook URL.
- Version tags are the ones in each repository. A directory listing on a platform marketplace is separate from the repository tag and is not tracked in this table.
