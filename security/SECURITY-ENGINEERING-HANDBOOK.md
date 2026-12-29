# SECURITY ENGINEERING HANDBOOK

> **Authority:** Enterprise Security Architecture derived from `dotnet-security` and `dotnet-xml`  
> **Status:** CANONICAL SECURITY SPECIFICATION  
> **Target Framework:** .NET 10 / C# 14 / Native AOT  

---

## 1. Security Taxonomy: Primitives vs Architecture vs Policy

| Tier | Concept | Examples in Ecosystem | Responsibility |
| :--- | :--- | :--- | :--- |
| **Tier 1: Primitives** | Cryptographic algorithms & byte operations | AES-256-GCM, SHA-256, HMAC, `CryptographicOperations.ZeroMemory` | Mathematical correctness & constant-time execution |
| **Tier 2: Architecture** | Defensive envelopes & protocol pipelines | Anti-XXE XML reader, SafeSocketsHttpHandler (SSRF), Native AOT XmlDSig C14N (`ADR-054`), SAML2 XSW defense, PKI OCSP/CRL/TSA (`ADR-047`) | Structural insulation against protocol attacks |
| **Tier 3: Policy** | Authorization & context decisions | ABAC ZeroTrust policy engine + PostgreSQL revocation (`ADR-052`), Multi-Tenancy RLS, RBAC permissions | Business access decisions |

> **CRITICAL ARCHITECTURAL DIRECTIVE:** A cryptographic primitive by itself does NOT make an application secure. True security requires architectural insulation (Anti-XXE, SSRF defense, RLS) and correct policy enforcement.

---

## 2. Core Security Invariants

## EL-SEC-001 — AES-256-GCM Authenticated Encryption & ZeroMemory

### Rule
All symmetric encryption of sensitive data (credentials, fiscal tokens, private keys) must use AES-256-GCM authenticated encryption. Plain CBC mode is strictly prohibited. Intermediate cryptographic keys and decrypted plaintext byte arrays must be immediately wiped using `CryptographicOperations.ZeroMemory`.

### Classification
MANDATORY

### Evidence
`dotnet-security/src/EricksonLopez.Security.Cryptography/Encryption/AesGcmAuthenticatedEncryptionEngine.cs`:
```csharp
public Result Decrypt(
    ReadOnlySpan<byte> ciphertext,
    ReadOnlySpan<byte> key,
    ReadOnlySpan<byte> nonce,
    ReadOnlySpan<byte> tag,
    ReadOnlySpan<byte> associatedData,
    Span<byte> plaintextDestination,
    out int bytesWritten)
```

### Why
GCM provides ciphertext integrity and authentication tag verification, preventing bit-flipping attacks. `ZeroMemory` prevents secrets from lingering in GC memory dumps or pagefiles.

---

## EL-SEC-002 — Strict Anti-XXE by Default

### Rule
Every `XmlReader` or XML processing routine across the ecosystem must strictly prohibit DTD processing (`DtdProcessing.Prohibit`) and set `XmlResolver = null`.

### Classification
MANDATORY

### Evidence
`dotnet-xml/src/EricksonLopez.Xml.Validation/XmlSchemaValidator.cs`:
```csharp
var settings = new XmlReaderSettings
{
    DtdProcessing = DtdProcessing.Prohibit,
    XmlResolver = null,
    MaxCharactersFromEntities = 0
};
```

### Why
Prevents XML External Entity (XXE) attacks, XML entity expansion bombs (Billion Laughs), and arbitrary server-side file disclosures when parsing untrusted external or regulatory XML payloads.

---

## EL-SEC-003 — SSRF & DNS Rebinding Defense via SafeSocketsHttpHandler

### Rule
All outgoing HTTP clients calling user-supplied URLs (webhooks, callback URLs, integration webhooks) must be configured with `SafeSocketsHttpHandler` from `EricksonLopez.Security.Network`. All RFC 1918 private CIDR blocks, loopback addresses (127.0.0.1, ::1), and cloud metadata endpoints (169.254.169.254) must be blocked at the socket level.

### Classification
MANDATORY

### Evidence
`dotnet-security/src/EricksonLopez.Security.Network/SafeSocketsHttpHandler.cs`.
