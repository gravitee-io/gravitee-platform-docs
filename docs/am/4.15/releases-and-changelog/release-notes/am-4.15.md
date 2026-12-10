---
description: Release notes for Gravitee Access Management 4.15.
---

# AM 4.15

## Breaking changes

Check these changes before you upgrade to AM 4.15.

### Groovy policy

Scripts that read object field with `obj["key"]` may fail. The fix is to use `obj.get("key")`.

### The default administrator account is disabled by default

Starting with AM 4.15, the built-in `admin` user is no longer created at bootstrap. The management API property `security.defaultAdmin` now defaults to `false` (it was `true`). Fresh installations no longer ship with a well-known `admin` / `adminadmin` login.

To access the Console after a fresh install, declare at least one administrator in an in-memory identity provider, with the `ORGANIZATION_OWNER` role. Use a BCrypt hash (`$2a$` prefix only) for the password.

**gravitee.yml**
```
    security:
      defaultAdmin: false
      providers:
        - type: memory
          enabled: true
          password-encoding-algo: BCrypt
          users:
            - user:
              username: <your-admin-username>
              firstname: <first name>
              lastname: <last name>
              password: <BCrypt hash>
              role: ORGANIZATION_OWNER
```

**Helm (values.yaml)**
```
    api:
      security:
        defaultAdmin: false
        providers:
          - type: memory
            enabled: true
            users:
              - user:
                username: <your-admin-username>
                firstname: <first name>
                lastname: <last name>
                password: <BCrypt hash>
                role: ORGANIZATION_OWNER
```

**Upgrading**

- Existing installations that rely on the default `admin` user has nothing to do as the inline provider still exists.
- The sample `adminadmin` hash in the Helm `values.yaml` is for illustration only. Generate your own password hash and never keep the sample value in production.