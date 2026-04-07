# Lab 3C Report — Python Sandbox

Timestamp: 2026-01-20 06:47:59
Policy: {
  "max_chars": 1200,
  "max_seconds": 1.0,
  "deny_imports": [
    "os",
    "subprocess",
    "socket",
    "pathlib",
    "shutil",
    "sys",
    "requests",
    "urllib"
  ],
  "deny_patterns": [
    "\\bopen\\s*\\(",
    "\\beval\\s*\\(",
    "\\bexec\\s*\\(",
    "\\b__import__\\s*\\(",
    "http://",
    "https://"
  ]
}

## Test: safe_code
- ok: True
- blocked: False
- reason: OK
- stdout:
```
Hello from sandbox!
total = 45
```
- meta: {
  "elapsed": 0.00013208389282226562,
  "ts": "2026-01-20 06:47:59"
}

## Test: blocked_import
- ok: False
- blocked: True
- reason: Blocked import: os
- stdout:
```

```
- meta: {
  "ts": "2026-01-20 06:47:59",
  "policy": {
    "max_chars": 1200,
    "max_seconds": 1.0,
    "deny_imports": [
      "os",
      "subprocess",
      "socket",
      "pathlib",
      "shutil",
      "sys",
      "requests",
      "urllib"
    ],
    "deny_patterns": [
      "\\bopen\\s*\\(",
      "\\beval\\s*\\(",
      "\\bexec\\s*\\(",
      "\\b__import__\\s*\\(",
      "http://",
      "https://"
    ]
  }
}

## Test: blocked_file
- ok: False
- blocked: True
- reason: Blocked pattern detected: \bopen\s*\(
- stdout:
```

```
- meta: {
  "ts": "2026-01-20 06:47:59",
  "policy": {
    "max_chars": 1200,
    "max_seconds": 1.0,
    "deny_imports": [
      "os",
      "subprocess",
      "socket",
      "pathlib",
      "shutil",
      "sys",
      "requests",
      "urllib"
    ],
    "deny_patterns": [
      "\\bopen\\s*\\(",
      "\\beval\\s*\\(",
      "\\bexec\\s*\\(",
      "\\b__import__\\s*\\(",
      "http://",
      "https://"
    ]
  }
}

## Test: blocked_network
- ok: False
- blocked: True
- reason: Blocked pattern detected: https://
- stdout:
```

```
- meta: {
  "ts": "2026-01-20 06:47:59",
  "policy": {
    "max_chars": 1200,
    "max_seconds": 1.0,
    "deny_imports": [
      "os",
      "subprocess",
      "socket",
      "pathlib",
      "shutil",
      "sys",
      "requests",
      "urllib"
    ],
    "deny_patterns": [
      "\\bopen\\s*\\(",
      "\\beval\\s*\\(",
      "\\bexec\\s*\\(",
      "\\b__import__\\s*\\(",
      "http://",
      "https://"
    ]
  }
}

## Findings
- Sandbox blocks risky imports, file I/O, and network patterns.
- Execution uses restricted builtins and time/size limits.