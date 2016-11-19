# TLS / SSL

### From
* https://hpbn.co/transport-layer-security-tls/

SSL protocol was implemented at the [[application layer|Osi model]], directly on top of TCP.

**When SSL is used correctly, a third-party observer can only infer the connection endpoints, type of encryption, as well as the frequency and an approximate amount of data sent**, but cannot read or modify any of the actual data.

The TLS protocol is designed to provide three essential services to all applications running above it: encryption, authentication, and data integrity.

* **Encryption** A mechanism to obfuscate what is sent from one host to another.
* **Authentication** A mechanism to verify the validity of provided identification material.
* **Integrity** A mechanism to detect message tampering and forgery.