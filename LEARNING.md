# Engineering learning journal

A record of project milestones, technical decisions and questions for further study. Entries distinguish repository evidence from personal reflections.

## Zosto — From mobile demo to a tested full-stack prototype

**Project milestone:** Zosto now separates its sample-data mobile demo from an authenticated inventory and expiry API backed by MongoDB.

**Technical decisions documented in the repository**
- Keep demo records separate from live account data.
- Validate product inputs and scope database queries to the authenticated account.
- Use revision checks to detect conflicting edits.
- Calculate restocking recommendations using explicit stock thresholds rather than claiming model-based predictions.
- Track product expiry batches separately from stock quantities.

**Verification:** Domain tests, MongoDB integration tests and Android bundle export passed in [GitHub Actions run 9](https://github.com/its-vinaychandra/Zosto/actions/runs/49786870778).

**Open questions:** How should live orders reconcile stock quantities? What historical data would be needed to evaluate demand forecasts? How should the mobile application behave during network outages?

**Remaining checks:** Physical-device testing and production deployment.

[Repository](https://github.com/its-vinaychandra/Zosto) · [Engineering audit](https://github.com/its-vinaychandra/Zosto/blob/master/docs/engineering-audit.md)

## Future entries

Personal experiment notes can be added after each completed exercise, with the problem, approach, observed results and links to supporting code.
