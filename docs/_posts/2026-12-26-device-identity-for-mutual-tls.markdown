---
layout: post
title:  "Device identity for mutual TLS: what to ship before post-quantum"
date:   2026-12-26 10:00:00 +0530
categories: security pqc tls mtls device-identity esp32 esp-idf esp-emu
excerpt: >-
  The key that identifies a device to its cloud is put in at the factory and
  stays for ten years or more. It cannot be post-quantum today, because the
  cloud does not accept such a key yet, and it is hard to replace later. This
  post works out what to provision now, why TLS 1.3 is the first decision, and
  how to plan the move in two steps.
---

![Device identity for mutual TLS: a chip holding a key inside a shield](/assets/device-identity/banner.svg)

A device that talks to a cloud proves who it is with a private key and a
certificate. This is mutual TLS: the server shows a certificate, and so does the
device. The key is put into the device on the production line.

Product teams now ask the same questions about that key. RSA-3072 or ECDSA
P-384? Which cipher suite? And what happens when RSA and ECDSA have to be
replaced by post-quantum algorithms, in a device that will be in service for
ten or fifteen years?

This post answers them for ESP32 devices. The short version:

- The choice between RSA and ECDSA matters less than it looks.
- The choice of TLS 1.3 matters more.
- The move to post-quantum cryptography is best planned as two separate steps.

In this post, "classical" means RSA and ECDSA, the algorithms a large quantum
computer is expected to break.

## The problem

Three facts make this harder than choosing a strong algorithm.

- **The cloud decides what a device may present.** A cloud service registers
  each device by its certificate, and today that means an RSA or ECDSA
  certificate. AWS IoT Core, for example, lists only RSA and ECDSA keys for
  device certificates at the time of writing. Until the service accepts
  post-quantum certificates from devices, a device cannot use one. The device
  maker does not control that date.
- **The device side is not ready either.** No current ESP32 chip protects a
  post-quantum private key in hardware, and the TLS library in ESP-IDF does not
  sign a handshake with one.
- **Replacing a key in the field is hard.** A later section explains why. For
  now, assume that a device keeps the key it leaves the factory with.

So the identity cannot be post-quantum now, and it cannot easily become
post-quantum later. The rest of this post shows a way through.

## Three jobs in one connection

A TLS connection does three separate jobs, and a quantum computer affects each
one differently.

| Job | What it does | Today | Effect of a quantum computer |
| --- | ------------ | ----- | ---------------------------- |
| Key exchange | Agrees on a secret for this session | ECDHE | Broken. Traffic recorded today can be decrypted later. |
| Authentication | Proves who each side is | RSA or ECDSA signature | Broken, but only from the day such a computer exists. |
| Record protection | Encrypts the data | AES-GCM | AES-256 stays safe. |

The difference between the first two rows is the centre of this post.

An attacker can record encrypted traffic now and keep it. If the key exchange
is broken in ten years, the recording can be decrypted then. The recording can
start today, so this attack is already possible.

A signature is different. It is checked once, during the handshake. Forging it
ten years later does nothing to a connection that ended ten years ago. A
classical device identity is therefore safe until a quantum computer actually
exists.

So the two jobs have different deadlines. Key exchange is urgent.
Authentication is not. But authentication has to be planned early, because its
key is put in at the factory.

## Why TLS 1.3 comes first

In TLS 1.2 the three jobs are tied together by one name. The cipher suite
`TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` says ECDHE key exchange, an RSA
certificate, and AES-256-GCM, all at once. Every combination needs its own
name, which is why more than 300 cipher suites are registered. A device with an
ECDSA certificate needs a different suite from a device with an RSA one.

TLS 1.3 negotiates each job by itself.

| | TLS 1.2 | TLS 1.3 |
| --- | --- | --- |
| Cipher suite | Key exchange, certificate type, cipher and hash | Cipher and hash only: `TLS_AES_256_GCM_SHA384` |
| Key exchange | Named by the cipher suite | `supported_groups` extension |
| Authentication | Named by the cipher suite | `signature_algorithms` extension |
| RSA signature in the handshake | Usually PKCS#1 v1.5 | RSA-PSS only |
| Device certificate on the wire | In the clear | Encrypted |
| Round trips before data | Two | One |
| Post-quantum algorithms | None, and none planned | Defined here only |

![TLS 1.2 and TLS 1.3 handshakes with a client certificate, side by side](/assets/device-identity/handshakes.svg)

Three rows of that table matter for a device.

**The jobs are independent.** A post-quantum key exchange is one new entry in
the list of groups. A post-quantum signature is one new entry in the list of
signature algorithms. Neither touches the cipher suite, and neither touches the
other. That is what makes two separate steps possible.

**The device certificate is encrypted.** In TLS 1.2 the device sends its
certificate before encryption starts. Anyone on the network path can read which
device is connecting. In TLS 1.3 only the server sees it.

**Post-quantum work happens in TLS 1.3 only.** The IETF has frozen TLS 1.2:
RFC 9851 says that it will get no post-quantum algorithms. A device that can
only speak TLS 1.2 has no way forward. Regulators say the same: US federal
agencies must support TLS 1.3 by January 2030.

This also answers the cipher suite question. In TLS 1.2 the answer depends on
the certificate:

| Identity | TLS 1.2 | TLS 1.3 |
| -------- | ------- | ------- |
| RSA-3072 | `TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384` | `TLS_AES_256_GCM_SHA384`, signature `rsa_pss_rsae_sha384` |
| ECDSA P-384 | `TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384` | `TLS_AES_256_GCM_SHA384`, signature `ecdsa_secp384r1_sha384` |

In TLS 1.3 it is one suite for both, now and after the move to post-quantum
algorithms. AES-256 and SHA-384 are also what CNSA 2.0 keeps. CNSA is the
algorithm list of the NSA for US national security systems, and many product
requirements are written against it.

## What a firmware update can change, and what it cannot

Put the three jobs next to where each one lives.

| Job | Lives in | Changed by |
| --- | -------- | ---------- |
| Record protection | Firmware | Firmware update |
| Key exchange | Firmware | Firmware update, once the server supports the new group |
| Authentication | A key from the factory, and the cloud's device registry | A new key in every device, and a cloud that accepts it |

Two of the three change with a firmware update. The third needs the factory,
the cloud and every device to agree. That is why authentication is the decision
to make before the first unit is built.

## The move in two steps

![The two steps: key exchange moves first, authentication later](/assets/device-identity/two-steps.svg)

**Step 1 is the key exchange.** ML-KEM is the post-quantum key exchange that
NIST has standardised. The device moves from ECDHE to a hybrid group, which
runs ECDHE and ML-KEM together, so the session stays safe if either one holds.
RFC 10024 defines three such groups, among them `X25519MLKEM768` and
`SecP384r1MLKEM1024`.

This closes the attack on recorded traffic. It is a firmware update. The
identity is not involved, and the cloud's device registry does not change. It
only needs the server to offer the group, and server-side TLS libraries already
do: OpenSSL has both groups since version 3.5.

On the device side this can be tried today. Espressif's
[esp-pqc](https://github.com/espressif/esp-pqc) component adds
`X25519MLKEM768` to the TLS 1.3 stack of ESP-IDF, without changes to ESP-IDF
itself. It is marked as experimental and meant for evaluation. That is the
right use at this point: measure the handshake time and the memory on your
chip before the day you need it.

**Step 2 is authentication.** ML-DSA is the post-quantum signature that NIST
has standardised. The device starts to present an ML-DSA certificate. This can
only happen when the cloud accepts such certificates. Until then the classical
identity keeps working, and it stays safe for as long as no quantum computer
exists.

The order follows the deadlines. The step that is urgent is also the easy one.
The step that is hard can wait, as long as it is prepared.

## The identity to ship today

For step 1 and for all the years before step 2, the device needs a classical
identity. Three candidates come up.

- **ECDSA P-256** is not broken. It is below the level that CNSA asks for,
  which is P-384 or RSA-3072. A product with a long life should not start with
  P-256 unless the hardware leaves no choice.
- **ECDSA P-384** has small keys and small certificates, and a key pair is
  generated in a moment.
- **RSA-3072** has larger certificates and slow key generation, but wide
  hardware support.

Against a quantum computer the three are equal: the same attack breaks all of
them. None is a step towards post-quantum cryptography. So choose by a
different question: where can the private key be kept?

| Key storage | Algorithm | Chips |
| ----------- | --------- | ----- |
| Digital Signature peripheral | RSA-3072 | ESP32-S2, S3, C3, C6, H2, C5, P4 |
| ECDSA peripheral | P-384 | ESP32-C5, ESP32-P4 |
| Encrypted NVS | Any | All |

With the two peripherals the hardware uses the key, and software never sees
it. In encrypted NVS the key is protected in flash, but it is in RAM during a
handshake. Check the table against the revision of your chip.

For most products today, RSA-3072 in the Digital Signature peripheral is the
best choice. Seven chip families can keep that key in hardware, against two for
ECDSA P-384, and RSA is the certificate type that clouds and CAs accept most
widely. Its two costs are small in practice: the slow key generation happens once, and it can happen in
the factory, and the larger certificate and signature add about 600 bytes to a
handshake. ECDSA P-384 is the choice on chips whose ECDSA peripheral supports
that curve, or where the size of the handshake matters more than hardware key
storage.

A larger classical key is not a way to buy time. RSA-4096 and ECDSA P-521 fall
to the same quantum attack as RSA-3072 and P-384, and both cost more today. The
Digital Signature peripheral takes an RSA-4096 key only on ESP32-S2, S3 and P4;
on the other chips its limit is 3072 bits. No chip keeps a P-521 key in
hardware, and there is no hybrid key exchange group built on P-521.

## Why not replace the key later

The obvious plan is to ship a classical key now and send a post-quantum one
later. In an embedded product this is harder than it sounds.

- **Hardware-bound keys do not move.** A key for the Digital Signature
  peripheral is encrypted with a secret in eFuse that software cannot read
  back. A new key needs a new eFuse secret. A chip has six key blocks, and
  Secure Boot and flash encryption use them too.
- **The new key needs a proof of origin.** The cloud must know that a request
  for a new certificate comes from the real device. The only proof the device
  has is its old key. That works while the old algorithm is still trusted, and
  not after.
- **The fleet is never all online.** Some devices are in a warehouse, some are
  switched off for a season. A change of identity takes years to reach them
  all.
- **Failure locks the device out.** A device that loses its identity halfway
  cannot connect to be repaired.
- **The backend must follow.** The device registry, the policies attached to
  each certificate, and any allow lists all refer to the old identity.

Renewing a certificate for the same key is a different matter. It is routine,
and a product should support it. Replacing the key is what is hard.

## Three ways to prepare for step 2

There is no single right answer for step 2. There are three reasonable ones,
and they differ in what is spent in the factory.

| # | Option | In the factory | When step 2 comes |
| - | ------ | -------------- | ----------------- |
| 1 | One classical identity | RSA-3072 or ECDSA P-384, nothing else | A new identity for each device, or the device is retired |
| 2 | One identity, room kept | The same, with a free eFuse key block and spare storage | A new key has protected storage waiting |
| 3 | Two identities | The classical one and an ML-DSA key pair | A certificate and a firmware update |

**Option 1: one classical identity** is a sound choice for many products. Step
1 is fully available, because the key exchange never touches the identity. The
identity stays safe until a quantum computer exists. NIST's transition plan
deprecates RSA and ECDSA after 2030 and disallows them after 2035. A product
whose service life ends before 2035 has little to gain from more. The price is
that a device still in service after that needs a new key, with all the
difficulties listed above.

**Option 2: one identity, room kept** costs almost nothing in the factory. One
eFuse key block is left unused, and the certificate storage is sized for a
larger chain. A later change of key stays hard, but the new key will have
protected storage waiting.

**Option 3: two identities** removes the key replacement altogether. The
production line provisions the classical identity that the cloud accepts today,
and an ML-DSA key pair for later. The ML-DSA public key is recorded with the
device. Its certificate can be issued at any time, because a CA needs only the
public key for that.

TLS 1.3 already has what is needed to use two identities. The server sends the
list of signature algorithms it accepts, and the device presents the
certificate that fits. A device with both shows the classical one to a server
that asks for RSA or ECDSA, and the ML-DSA one to a server that asks for
ML-DSA. The cloud decides the day, and nothing has to be replaced on the
device.

NIST expects the same pattern. Its transition plan says that classical and
post-quantum certificate hierarchies will be used side by side during the
transition.

The cost of the second identity in option 3 is moderate.

| | ECDSA P-384 | RSA-3072 | ML-DSA-65 |
| --- | --- | --- | --- |
| Public key | 97 bytes | 384 bytes | 1952 bytes |
| Signature | about 104 bytes | 384 bytes | 3309 bytes |
| Private key to store | 48 bytes | about 1.8 kB | 32-byte seed |

An ML-DSA private key can be kept as a 32-byte seed, so it costs little to
store. A certificate chain grows to several kilobytes, which matters for
receive buffers and for slow links.

Option 3 also has limits, and they should be stated plainly.

- No current chip uses an ML-DSA key in hardware. The seed can be encrypted at
  rest, but signing happens in software.
- The Mbed TLS that ships with ESP-IDF cannot sign a handshake with ML-DSA
  yet. esp-pqc lets a device verify a server's ML-DSA-65 certificate, but not
  present one of its own. The key can be provisioned today and not used today.
- The use of ML-DSA in TLS 1.3 is approved by the IETF but not yet published
  as an RFC.

So the second identity keeps an option open. It is not a finished migration,
and it suits a long-lived product with a hardware-bound key more than a
short-lived one.

## An example: the part that can be built today

The example for this post covers what can be built and tested today: mutual
TLS 1.3 with a classical identity. Three identities can be selected, and the
TLS setup is the same for all of them.

| Identity | Private key | Created |
| -------- | ----------- | ------- |
| RSA-3072 in NVS (default) | Software key in NVS, which can be encrypted | On the device, on the first boot |
| RSA-3072 in the Digital Signature peripheral | Used by hardware only | In the factory, here a script |
| ECDSA P-384 in NVS | Software key in NVS, which can be encrypted | On the device, on the first boot |

- The firmware offers TLS 1.3 only, with `TLS_AES_256_GCM_SHA384` and
  `secp384r1`. ESP-IDF v6.1 cannot select the group in the firmware; there the
  server, which accepts `secp384r1` only, asks for it.
- A key in NVS is generated on the device and never leaves it. It is a PSA
  Crypto key without the export permission. NVS can be encrypted with a key
  from the HMAC peripheral.
- For a key in NVS, the device prints a certificate signing request. A small
  test CA, built on the `openssl` command, signs it.
- The server is `openssl s_server`, set to demand a client certificate.

The ECDSA peripheral is not used, because it supports P-384 on two chips only.

### Run it without hardware

The steps below use [ESP Emulator](https://github.com/espressif/esp-emulator)
with an ESP32-C3 image and ESP-IDF v6.1 or later. No board is needed. In the
emulator the host is reachable at `10.0.2.1`.

```sh
git clone https://github.com/mahavirj/esp32-examples.git
cd esp32-examples/mtls_device_identity
tools/pki.sh init 10.0.2.1
tools/pki.sh server
```

`10.0.2.1` is also the default server address of the example, so nothing has
to be configured. In a second terminal, build and start the emulator with its
console on a TCP port:

```sh
idf.py set-target esp32c3
idf.py build merge-bin
esp-emu --chip esp32c3 --firmware build/merged-binary.bin \
        --net "user,net=10.0.2.0/24" --uart-tcp 127.0.0.1:5555
```

In a third terminal, open the console:

```sh
nc 127.0.0.1 5555
```

### One profile, three identities

**RSA-3072 in NVS.** On the first boot the device generates an RSA-3072 key
and prints a certificate signing request. Copy the request into a file, sign
it with `tools/pki.sh sign device.csr`, and paste the certificate into the
console:

```text
I (15984) mtls_example: Certificate accepted
I (15984) mtls_example: Identity in use: RSA-3072 key, certificate of 815 bytes
I (15994) mtls_example: Key waiting for a certificate: no
I (15994) mtls_example: Connecting to 10.0.2.1:8443 with RSA-3072 identity
I (18684) mtls_example: Handshake done: TLSv1.3, TLS1-3-AES-256-GCM-SHA384
I (18694) mtls_example: Server: Peer signature type: rsa_pss_rsae_sha384
I (18694) mtls_example: Server: Shared groups: secp384r1
I (18694) mtls_example: Server: New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
I (18694) mtls_example: Mutual TLS OK, 8664 bytes received
```

The `Server:` lines are what OpenSSL saw.

**RSA-3072 in the Digital Signature peripheral.** This is the identity the
post recommends, and it is made before the device runs. A script does the work
of a factory station: it generates the key, has the test CA certify it, and
encrypts it for the peripheral with a random HMAC key.

```sh
pip install esp-secure-cert-tool
tools/pki.sh ds esp32c3
```

The script prints the `espefuse.py` command that burns the HMAC key into an
eFuse key block. On a real chip this cannot be undone. In the emulator the
eFuses are a file, so the burn can be tried freely. Stop the emulator from the
previous step first, then start one in download mode and burn the key into the
file:

```sh
head -c 336 /dev/zero > efuse.bin
esp-emu --chip esp32c3 --efuse efuse.bin --strap-mode 0x02 --uart-tcp 127.0.0.1:5555 &
espefuse.py --chip esp32c3 --port socket://localhost:5555 --before no-reset --do-not-confirm \
    burn_key BLOCK_KEY1 pki/ds/hmac_key.bin HMAC_DOWN_DIGITAL_SIGNATURE
kill -INT %1
```

Then select "RSA-3072 in the Digital Signature peripheral" in
`idf.py menuconfig`, build again, and add `--efuse efuse.bin` to the `esp-emu`
command. The device has nothing to ask for, and connects at once:

```text
I (4095) mtls_example: Identity in use: RSA-3072 (DS peripheral) key, certificate of 1165 bytes
I (4095) mtls_example: Connecting to 10.0.2.1:8443 with RSA-3072 (DS peripheral) identity
I (5975) mtls_example: Handshake done: TLSv1.3, TLS1-3-AES-256-GCM-SHA384
I (5985) mtls_example: Server: Peer signature type: rsa_pss_rsae_sha384
I (5985) mtls_example: Server: Shared groups: secp384r1
I (5985) mtls_example: Server: New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
I (5985) mtls_example: Mutual TLS OK, 8672 bytes received
```

The server cannot tell the two RSA identities apart. The difference is on the
device: here the private key is never in RAM, and the device cannot replace it.
The console of this build has no command for a new key.

**ECDSA P-384 in NVS.** This one needs the default build again, where the key
is in NVS. Type `newkey p384`, sign the new request, and paste the
certificate:

```text
I (27214) mtls_example: Certificate accepted
I (27214) mtls_example: Identity in use: ECDSA P-384 key, certificate of 512 bytes
I (27214) mtls_example: Key waiting for a certificate: no
I (27214) mtls_example: Connecting to 10.0.2.1:8443 with ECDSA P-384 identity
I (29764) mtls_example: Handshake done: TLSv1.3, TLS1-3-AES-256-GCM-SHA384
I (29774) mtls_example: Server: Peer signature type: ecdsa_secp384r1_sha384
I (29774) mtls_example: Server: Shared groups: secp384r1
I (29774) mtls_example: Server: New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
I (29784) mtls_example: Mutual TLS OK, 7015 bytes received
```

Same cipher suite, same key exchange. Only the signature type changed. This is
the independence that TLS 1.3 promises, seen from the server.

The key could be replaced here only because it is in NVS. The example does it
to show that the rest of the TLS setup is not affected. It is not advice to do
this across a fleet.

The logs above are from the emulator. The two NVS identities were also run on
an ESP32-C3 board. There the RSA-3072 key took 39 seconds to generate, and a
handshake took about 4 seconds with either identity. The Digital Signature
peripheral identity was run in the emulator only.

### Two things the example ran into

**A rejected certificate looks like a successful handshake.** In TLS 1.3 the
server checks the device certificate after the device has finished its side of
the handshake. With a server that does not trust the device, the log reads:

```text
I (6344) mtls_example: Handshake done: TLSv1.3, TLS1-3-AES-256-GCM-SHA384
E (6354) esp-tls-mbedtls: read error :-0x7780
E (6354) mtls_example: No answer: the server did not accept the client certificate
```

A device must not treat "handshake done" as "authenticated". Only the first
read shows whether the server accepted the device.

**An RSA key needs two signature schemes.** TLS 1.3 accepts only RSA-PSS in
the handshake. The certificate signing request is signed with PKCS#1 v1.5. A
PSA key permits one algorithm, and Mbed TLS allows a second one. The order
matters: with RSA-PSS as the first, Mbed TLS produced a request that claimed
PKCS#1 v1.5 and carried a PSS signature, and the CA rejected it. An ECDSA key
has no such problem.

## What this does not fix

- **Secure Boot is classical too.** The firmware that holds all of this is
  checked with RSA or ECDSA, and the digest of that key is fixed in eFuse. An
  [earlier post]({% post_url 2026-12-15-post-quantum-ota-with-lms %}) looks at
  that side.
- **The ML-DSA key has no hardware home yet.** Until chips protect it, a
  second identity in the factory is a key in encrypted storage.
- **The cloud sets the date for step 2.** A device can be ready and still
  wait.

## Key takeaways

- **Use TLS 1.3.** It separates key exchange, authentication and record
  protection, and it is the only version that gets post-quantum algorithms.
- **One cipher suite covers everything:** `TLS_AES_256_GCM_SHA384`, for RSA and
  ECDSA identities, now and later.
- **RSA-3072 or ECDSA P-384 is a question of key storage,** not of quantum
  resistance. Neither is a step towards post-quantum, and neither is a larger
  key. On most ESP32 chips the answer is RSA-3072 in the Digital Signature
  peripheral.
- **Key exchange is the urgent step and the easy one.** It follows the
  firmware.
- **Authentication can wait, but not be forgotten.** It is safe until a
  quantum computer exists, and it is the part that lives in the factory.
- **Replacing a key in the field is the hard part.** One classical identity is
  fine for a product that retires in time. A long-lived one can carry a second
  key from the factory and let the server choose when to use it.

## Links

- The example: <https://github.com/mahavirj/esp32-examples/tree/main/mtls_device_identity>
- RFC 8446, The Transport Layer Security (TLS) Protocol Version 1.3: <https://www.rfc-editor.org/rfc/rfc8446>
- RFC 9851, TLS 1.2 is in Feature Freeze: <https://www.rfc-editor.org/rfc/rfc9851>
- RFC 10024, Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3: <https://www.rfc-editor.org/rfc/rfc10024>
- Use of ML-DSA in TLS 1.3 (IETF draft): <https://datatracker.ietf.org/doc/draft-ietf-tls-mldsa/>
- AWS IoT Core, X.509 client certificates: <https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html>
- FIPS 203, ML-KEM: <https://csrc.nist.gov/pubs/fips/203/final>
- FIPS 204, ML-DSA: <https://csrc.nist.gov/pubs/fips/204/final>
- NIST IR 8547, Transition to Post-Quantum Cryptography Standards: <https://csrc.nist.gov/pubs/ir/8547/final>
- NSA, CNSA 2.0 FAQ: <https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF>
- RFC 7030, Enrollment over Secure Transport: <https://www.rfc-editor.org/rfc/rfc7030>
- esp-pqc, post-quantum algorithms for ESP-IDF: <https://github.com/espressif/esp-pqc>
- esp_secure_cert_mgr, the partition and tool for a DS identity: <https://github.com/espressif/esp_secure_cert_mgr>
- ESP-IDF, Digital Signature peripheral: <https://docs.espressif.com/projects/esp-idf/en/latest/esp32c3/api-reference/peripherals/ds.html>
- ESP Emulator: <https://github.com/espressif/esp-emulator>
