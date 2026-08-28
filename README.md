# odpalajsbd Allegro API

Public information about **odpalajsbd**, an internal integration for **Odpalaj / Small Blue Dot Sp. z o.o.**

## Purpose

The application is intended for internal sales and e-commerce analytics for our own Allegro seller account. Its scope includes:

- retrieving offer information, orders, sales data and account billing data through the official Allegro REST API, within granted permissions;
- analysing Allegro Ads performance using available reports and authorised data sources;
- preparing internal Power BI reports.

The application is not offered as a service to third parties. This repository contains documentation only, not the application source code or operational data.

## API identification

Application name: `odpalajsbd`  
Version: `1.0.0`

User-Agent header:

```text
odpalajsbd/1.0.0 (+https://github.com/michalprogramowanko/odpalajsbd-allegro-api)
```

The application name must match the name registered in Allegro Developer Apps. Include this header in every Allegro API request and update the version when the application changes.

## Security and contact

No API credentials, access tokens, refresh tokens, customer data or sales exports are stored in this repository.

For questions about this integration, [open a GitHub issue](https://github.com/michalprogramowanko/odpalajsbd-allegro-api/issues). Do not include credentials or customer information in public issues.

## References

- [Allegro REST API documentation](https://developer.allegro.pl/)
- [Allegro User-Agent requirements](https://developer.allegro.pl/faq)
- [Allegro User-Agent generator and validator](https://apps.developer.allegro.pl/user-agent)
