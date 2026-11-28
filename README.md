# Security audit: aio-libs/aiohttp

Date: 2026-11-28 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 9 issue(s): 5 critical, 3 high, 1 medium.

## Findings

### 1. [HIGH] Hardcoded credentials

**CWE-798** | `examples/token_refresh_middleware.py` line 267

Credentials hardcoded in source. Anyone with repo access can extract them.

```
refresh_token="demo_refresh_token_12345",
```

**Fix:** Use os.environ.get('SECRET') or a secrets manager. Never commit credentials.
---

### 2. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/test_http_exceptions.py` line 27

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
err2 = pickle.loads(pickled)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 3. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/test_http_exceptions.py` line 60

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
err2 = pickle.loads(pickled)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 4. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/test_http_exceptions.py` line 92

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
err2 = pickle.loads(pickled)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 5. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/test_http_exceptions.py` line 124

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
err2 = pickle.loads(pickled)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 6. [CRITICAL] Insecure deserialization

**CWE-502** | `tests/test_http_exceptions.py` line 157

Deserializing untrusted data with pickle or yaml.load. Attacker executes arbitrary code.

```
err2 = pickle.loads(pickled)
```

**Fix:** Use json for data, yaml.safe_load() for YAML. Never unpickle untrusted input.
---

### 7. [HIGH] Path traversal via unsanitized input

**CWE-22** | `tests/test_client_request.py` line 923

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
testfile = (tmp_path / "tmpfile").open("w+b")
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 8. [HIGH] Path traversal via unsanitized input

**CWE-22** | `tests/test_helpers.py` line 136

File path built from user input. Attacker reads/writes arbitrary files using ../ sequences.

```
with file_path.open("w+b") as fp:
```

**Fix:** Use os.path.realpath() and verify result starts with the expected base directory.
---

### 9. [MEDIUM] Weak hash for security use

**CWE-328** | `aiohttp/web_ws.py` line 323

MD5/SHA-1 used for passwords or tokens. Both are broken for this purpose.

```
hashlib.sha1(key.encode() + WS_KEY).digest()
```

**Fix:** Use bcrypt, scrypt, or argon2 for passwords. SHA-256+ for integrity checks.
---
