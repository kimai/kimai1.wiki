## Multi-site installation

Kimai should support multi-site installation, meaning that every table in the database gets a new column "site". The default installer will always create a site with the ID 1. 

Sites should either be detected through either the username, the URL or a combination of both.

The database layer then needs to inject this site ID auto-magically to prevent any kind of cross-site injection (in the sense of a kimai site).

This feature could allow users to create a hosted version of Kimai.

## Framework usage

We have to decide which Framework we should use in a refactored version of Kimai.
There are several choices:
- Zend Framework 1 (deprecated and should not be used for a new core)
- Zend Framework 2
- Symfony 2
- Laravel (a framework on top of Symfony)
- ???

## Database abstraction

The next version of Kimai needs a proper database abstraction layer. We should choose between one of:
- Doctrine
- Propel
