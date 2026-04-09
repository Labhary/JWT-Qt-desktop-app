# JWT Tool — Qt Desktop App

A desktop application built with C++ and Qt that replicates the core functionality of [jwt.io](https://jwt.io). It allows you to encode, decode, and verify JSON Web Tokens (JWT) using HMAC-based algorithms, directly from a desktop GUI.

---

## What it does

- **Encode** — takes a JSON header, JSON payload, and a secret key, and generates a signed JWT token
- **Decode** — takes an encoded JWT, decodes the header and payload, and verifies the signature
- **Verify** — validates the HMAC signature against the provided secret key
- **Live algorithm switching** — changing the algorithm in the dropdown updates the header and signature formula label in real time
- **Base64 secret support** — optional checkbox to treat the secret key as Base64-encoded before signing
- **Color-coded token display** — header in red, payload in purple, signature in blue (matching jwt.io style)
- **Clear button** — resets the encoded token field

---

## Supported algorithms

| Algorithm | Hash Function |
|-----------|--------------|
| HS256 | HMAC-SHA256 |
| HS384 | HMAC-SHA384 |
| HS512 | HMAC-SHA512 |

---

## How it works

JWT tokens have three parts separated by dots:

```
base64url(header) . base64url(payload) . base64url(HMAC(header.payload, secret))
```

The app implements this manually using Qt's `QMessageAuthenticationCode` and `QCryptographicHash` — no external JWT library is used.

**Encoding flow:**
1. Reads header and payload as JSON from the text editors
2. Validates JSON format and checks that the `alg` field matches the selected algorithm
3. Base64url-encodes both parts
4. Computes HMAC signature using the selected algorithm and secret key
5. Concatenates all three parts and displays the token

**Decoding flow:**
1. Splits the token into its three parts
2. Base64url-decodes header and payload
3. Recomputes the expected HMAC signature
4. Compares with the token's signature — displays an error if they don't match
5. Populates the header and payload editors with the decoded JSON

---

## Requirements

- Qt 5 or Qt 6
- Qt Creator (recommended) or `qmake` + C++ compiler

---

## Build and run

**Using Qt Creator:**
1. Open `jwt.pro` in Qt Creator
2. Click **Build** then **Run**

**Using command line:**
```bash
qmake jwt.pro
make
./JwtProject
```

---

## Project structure

```
JWT-Qt-desktop-app/
├── main.cpp        # Full application — logic + GUI
├── jwt.pro         # Qt project file
└── .gitignore
```
