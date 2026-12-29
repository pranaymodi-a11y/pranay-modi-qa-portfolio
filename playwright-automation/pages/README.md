# Playwright Page Objects

This directory is for Playwright page objects and reusable browser automation components.

## Recommended Structure

- One page object per application page
- Locators grouped with the page they belong to
- Reusable actions with clear method names
- Assertions kept in tests or dedicated assertion helpers
- Test data kept outside page objects

Avoid hard-coded credentials and environment-specific URLs.
