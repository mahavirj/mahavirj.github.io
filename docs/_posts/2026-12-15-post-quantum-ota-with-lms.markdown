---
layout: post
title:  "Post-quantum firmware updates for ESP32 devices already in the field"
date:   2026-12-15 10:00:00 +0530
categories: security pqc lms secure-boot ota esp32 esp-idf esp-emu
excerpt: >-
  A device shipped today may still be in service when RSA and ECDSA signatures
  can be forged. Its ROM cannot change, but its update path can. This post looks
  at LMS, the hash-based signature scheme that NIST has approved and the NSA
  recommends for firmware, and at how it fits a device that already has Secure
  Boot and secure OTA enabled.
---

![Post-quantum OTA with LMS: a hash tree inside a shield](/assets/lms-ota/banner.svg)

A connected device often stays in service for ten or fifteen years. Every
firmware update it accepts in that time is protected by one thing: a signature.
On an ESP32 today that signature is RSA or ECDSA.

Both are expected to fall to a large quantum computer. Nobody knows when such a
machine will exist. Governments and standards bodies have stopped waiting to
find out, and have set dates for moving away.

New chips can get a new ROM. Devices that are already installed cannot. This
post is about those devices: what the real threat to them is, which
post-quantum scheme fits them, and what can be done with a software update
alone. It ends with a proof of concept on an emulated ESP32-C6.

## The threat is the network, not the screwdriver

Suppose an attacker can one day forge the signature on your firmware. There are
two ways to use that.

- **Physical.** Open the device, connect to the flash chip, and write a forged
  bootloader. This works on one device at a time, and the attacker must hold
  each one.
- **Remote.** Get a forged image to the device through its update path. This
  works on every device at once, from anywhere.

The second one is the threat that grows with the number of devices. It is also
the one that software can still fix.

One point is easy to miss. The update is usually downloaded over TLS, and TLS
certificates use RSA or ECDSA too. An attacker who can forge signatures can
also pretend to be the update server. So the channel does not protect the
image. Only the signature on the image itself does.

## Why act before the quantum computer exists

With encryption there is a well-known reason to hurry: someone can record
traffic today and decrypt it later. Signatures are different. A signature only
has to be strong at the moment it is checked.

So why move now? Because of how the fix is delivered.

The fix is a firmware update that teaches the device a new, post-quantum check.
That update is itself signed with the old scheme. It can only be trusted while
the old scheme is still safe. Once RSA and ECDSA can be forged, it is too late
to send it: a device could not tell your update from the attacker's.

The window for the migration closes on the day the old signatures fail, and
nobody will announce that day in advance.

The published timelines reflect this:

- The NSA's CNSA 2.0 rules for US national security systems treat firmware
  signing as the most urgent case, because the check is often fixed for the
  life of a product. New purchases must use the new algorithms from January
  2027, and equipment that cannot support them must be phased out by the end
  of 2030.
- NIST's transition plan (IR 8547, final since October 2026) deprecates RSA
  and ECDSA signatures after 2030 and disallows them after 2035.

## LMS in plain English

LMS (Leighton-Micali Signatures) is a **hash-based** signature scheme. NIST
approved it in SP 800-208, and gives firmware updates for small devices as an
example of where it fits. CNSA 2.0 names it for firmware signing.

The idea is old and simple. A **one-time signature** can be built from nothing
but a hash function, but each key can sign only one message. LMS generates many
one-time keys and arranges their fingerprints in a tree. The top of the tree is
the public key. A signature is a single one-time signature, plus the short path
that proves this key belongs to the tree.

Think of a book of numbered cheques. The bank knows the book. Each cheque can
be used once. When the book is empty, you need a new book.

Three properties make LMS a good fit for a small device:

- **Its security rests on the hash function alone.** There is no new
  mathematics to trust. If SHA-256 holds, LMS holds.
- **Verification is only hashing.** A chip that has a SHA-256 accelerator
  already has everything it needs.
- **Keys and signatures are small** by post-quantum standards.

| Scheme | Public key | Signature | The verifier needs |
| :--- | ---: | ---: | :--- |
| ECDSA P-256 | 64 bytes | 64 bytes | Elliptic curve arithmetic |
| RSA-3072 | 384 bytes | 384 bytes | Big-number arithmetic |
| **LMS, SHA-256/192, height 15** | **48 bytes** | **1,020 bytes** | **SHA-256** |
| ML-DSA-65 | 1,952 bytes | 3,309 bytes | SHAKE, lattice arithmetic |
| ML-DSA-87 | 2,592 bytes | 4,627 bytes | SHAKE, lattice arithmetic |
| SLH-DSA-SHA2-128s | 32 bytes | 7,856 bytes | SHA-256, far more hashing |

"SHA-256/192" means ordinary SHA-256 with the output cut to 24 bytes. It is the
variant CNSA 2.0 recommends. It needs no new hash hardware.

The LMS sizes are for the bare key and signature. Tools usually store them in a
format called HSS, which adds a 4-byte header to each. That is why the tests
below show 52 and 1,024 bytes.

HSS can also chain several trees together, so that one tree signs the key of
the next. NIST approves that. The NSA does not: CNSA 2.0 allows a single tree
only. Everything in this post uses a single tree, and the verifier refuses a
key that has more than one.

## The catch is on the signing side

LMS is **stateful**: the signer has to remember which one-time keys are used
up. It must never use the same one-time key twice. If it does, the two
signatures together give an attacker enough to start forging others.

That sounds easy to avoid. In practice it is the whole difficulty:

- A private key restored from a backup may have an old counter.
- Two build machines sharing one key file will collide.
- A cloned virtual machine carries a copy of the state.

For this reason SP 800-208 requires that keys are generated and used inside a
hardware security module that does not let the private key out, not even in
encrypted form.

The number of signatures is also fixed when the key is made. A tree of height
15 gives 32,768 of them, and a tree of height 20 gives about a million. The
first is plenty for releases. Signing every CI build needs the second.

None of this touches the device. The verifier holds no state and no secret.

## What can change on a deployed device

![Which signature each stage checks, at boot and at update time](/assets/lms-ota/who-checks-what.svg)

A device with Secure Boot V2 checks signatures in three places.

1. The **ROM** checks the bootloader. The ROM is fixed in silicon and knows
   only RSA and ECDSA. This cannot change.
2. The **bootloader** checks the app at every boot.
3. The **running app** checks a new image before an OTA update is accepted.

The third check is the one a remote attacker has to pass, and it lives in code
that an ordinary OTA update can replace. So the plan is short: add an LMS check
there.

The LMS public key travels inside the app image. Each firmware release then
verifies the next one. This also gives key rotation for free: a release signed
with the old key can carry a new LMS public key, long before the old tree runs
out.

The bootloader can gain the same check, but that needs a custom bootloader and
a bootloader update in the field. ESP-IDF calls that an unsafe update: a power
cut at the wrong moment can leave the device unable to boot. Treat it as a
second, optional step. The rest of this post leaves the boot-time check to the
existing Secure Boot chain.

## Should LMS be combined with a classical scheme?

There are two different answers, for two different situations.

**For a new design, it is not required.** Hybrid signatures exist to guard
against a surprise in new mathematics, such as lattices. LMS uses no new
mathematics. The German (BSI) and French (ANSSI) security agencies both ask
for post-quantum signatures to be paired with a classical one, and both make
an exception for hash-based signatures such as LMS. The NSA does not require
hybrids at all.

A classical partner still buys something. If a one-time key is ever reused,
LMS breaks at once. A second, classical signature keeps the image protected
until quantum attacks are real. For a team that is new to HSMs, that safety
net is worth a few hundred bytes.

**For a deployed device, there is no choice to make.** The ROM and the existing
bootloader will keep asking for the RSA or ECDSA signature for as long as the
device lives. LMS is added on top. Every image carries both signatures.

What matters is the rule that joins them. It must be **both**, never
**either**:

| Rule | A remote attacker must break | Result |
| :--- | :--- | :--- |
| Classical only (today) | RSA or ECDSA | Falls to a quantum computer |
| Classical **or** LMS | The weaker of the two | No better than today |
| Classical **and** LMS | Both | Holds as long as either one holds |

With "both", adding LMS can never make a device weaker than it is now. If the
LMS code has a bug, or the LMS key is handled badly, the classical signature
is still there.

## If Secure Boot and secure OTA are already enabled

This is the best starting position. The device already has a working, trusted
update path, and that is exactly what is needed to deliver the new check. The
migration looks like this:

1. **Create the LMS key in an HSM.** Choose the tree height for the number of
   releases you expect over the life of the product.
2. **Ship one bridge release.** It is signed with the existing key, as always,
   so every device accepts it. It contains the LMS verifier and the LMS public
   key.
3. **From then on, sign every release twice.** The running firmware refuses
   any update that lacks a valid LMS signature. The ROM and bootloader keep
   checking the classical one.
4. **Raise the anti-rollback version**, if the product uses it, so that
   firmware from before the bridge release is refused.
5. **Optionally, update the bootloader** so the LMS signature is checked at
   every boot as well. This needs a custom bootloader.

The LMS signature and public key sit in their own 4 KB sector after the image
and after the existing signature. The bootloader reads the image length from
the image itself and ignores what follows, so it boots a double-signed image
without knowing LMS exists.

Step 2 is the one with a deadline. It has to reach the devices while the old
signatures can still be trusted.

## A proof of concept

To check that this is practical, I wrote an example that does exactly the
bridge step: an OTA update is accepted only if it carries a valid LMS
signature. The check lives entirely in the application. Nothing in ESP-IDF or
in the bootloader changes.

The code is here:
[`lms_ota`](https://github.com/mahavirj/esp32-examples/tree/main/lms_ota)

It was tested on an emulated ESP32-C6 in
[ESP Emulator](https://github.com/espressif/esp-emulator) (`esp-emu`), with a
small HTTPS server on the same machine, built with ESP-IDF v6.1. It is an
experiment, not a product feature.

- **The verifier is a small component.** It uses SHA-256 from the PSA Crypto
  API, so it uses the chip's SHA hardware.
- **The check runs before the update is accepted.** The image is downloaded
  into the spare OTA partition and verified there. Only then is the standard
  ESP-IDF update check allowed to run and switch partitions.
- **The image says which key signed it.** The signature sector carries the
  signer's public key, as Secure Boot V2 does. The device does not trust that
  copy. It compares it with its own key first, and then verifies with its own
  key.
- **A refused image is wiped.** If the download or any check fails, the start
  of the image is erased, so the bootloader can never fall back to it.
- **Signing uses a reference tool.** Keys and signatures come from Cisco's
  [hash-sigs](https://github.com/cisco/hash-sigs). Its `192` branch supports
  the SHA-256/192 parameter sets.
- **The parameter set** is LMS with SHA-256/192, which CNSA 2.0 recommends,
  with tree height 15 and Winternitz parameter 8, the setting that gives the
  smallest signature. Height 20 works the same way and adds 120 bytes to each
  signature.

Before going near the chip, the verifier was checked on a PC against the Cisco
tool for 12 parameter sets. For each one, a bit was flipped in every byte of
the signature and of the public key in turn, and every attempt was rejected.

Generating the key and signing an image looks like this:

```sh
demo genkey fw "SHA192,15/8"
python tools/lms_sign.py --tool demo --key fw -o lms_ota_signed.bin build_v2/lms_ota.bin
```

### A signed update

The device runs version 1.0.0 and the server offers version 2.0.0:

```text
I (104) lms_ota: Running firmware version 1.0.0
I (5084) lms_ota: Downloading version 2.0.0
I (6404) lms_image: LMS signature verified: 1024 byte signature over 1085440 bytes
I (6514) lms_ota: Update accepted, restarting
...
I (194) lms_ota: Running firmware version 2.0.0
```

The 1,024 bytes are the 1,020-byte LMS signature plus the 4-byte HSS header.
The new image was then started by the stock bootloader, which knows nothing
about the extra sector.

### Updates that must be refused

The device makes three checks in turn: is there a signature sector, is the key
in it the trusted one, and is the signature valid.

| Image offered | Refused by |
| :--- | :--- |
| Not signed | Sector check |
| Signed with a different LMS key | Key check |
| Trusted key copied in, signed with a different key | Signature check |
| One signature bit flipped | Signature check |
| One bit flipped in the app | Signature check |
| One bit flipped in the padding after the app | Signature check |

In every case the device kept running version 1.0.0. This is the log for the
wrong key:

```text
I (5074) lms_ota: Downloading version 2.0.0
E (6324) lms_image: Image is signed with an LMS key that this firmware does not trust
E (6324) lms_ota: Update rejected by the LMS check: ESP_ERR_NOT_ALLOWED
I (6324) lms_ota: Still running version 1.0.0
```

### Both signatures, not either

The last test turns on ESP-IDF's RSA app signing as well, so that the device
checks two signatures on every update.

| Image offered | LMS check | RSA check | Updated? |
| :--- | :---: | :---: | :---: |
| Signed with both keys | Pass | Pass | Yes |
| LMS only | Pass | Fail | No |
| LMS, and RSA with the wrong key | Pass | Fail | No |
| RSA only | Fail | Not reached | No |

```text
I (5953) lms_image: LMS signature verified: 1024 byte signature over 1114112 bytes
E (6003) esp_image: Secure boot signature verification failed
E (6023) lms_ota: Update rejected by the standard image checks: ESP_ERR_OTA_VALIDATE_FAILED
I (6023) lms_ota: Still running version 1.0.0
```

### What it cost

| Item | Measured |
| :--- | :--- |
| Verifier code | 2.5 kB |
| Image and partition glue code | 1.3 kB |
| Working memory for the recommended parameter set | 646 bytes |
| Public key, with the HSS header | 52 bytes |
| Signature, with the HSS header | 1,024 bytes, in a 4 KB sector |
| Hashing per verification | About 3,000 SHA-256 computations (2,568 to 3,588 in these runs), plus one pass over the image |

The proof of concept has clear limits. It was run on an emulator, not on a
board, and only for the ESP32-C6. Hardware Secure Boot and flash encryption
were not enabled; the two-signature test used ESP-IDF's signed-apps mode,
which uses the same signature format. It has no fault-injection hardening.

## What this does not fix

It is fair to say where the approach stops.

- **A physical attacker with a quantum computer.** The ROM trusts only RSA or
  ECDSA. Someone who can forge those and can write to the flash can replace
  the bootloader. Only new silicon closes this.
- **A software bug plus a quantum computer.** If an attacker can already run
  code on the device through some other flaw, the update check is not in their
  way.
- **An old release.** A signature proves who made an image, not that it is
  new. An attacker can offer an older, genuinely signed release that has a
  known bug. ESP-IDF's anti-rollback feature is the answer to that.
- **The signing side.** A device-side check is only as good as the process
  that protects the LMS private key and its state.

What it does fix is the attack that reaches every device at once: a forged
update, sent over the network.

## Key takeaways

- **The remote attack is the one that reaches every device**, and the update
  check is code that an update can change.
- **The migration has a deadline.** The bridge release must arrive while the
  old signatures are still trusted.
- **LMS suits small devices.** A 48-byte key, a 1 kB signature, and a verifier
  that needs only SHA-256.
- **The difficulty is state.** Sign from an HSM, and never copy the private
  key.
- **On a deployed device LMS is added, not swapped in.** Require both
  signatures, never either.
- **A verifier fits in about 2.5 kB**, and it rejected every damaged image in
  the tests above.

## Links

- The example: <https://github.com/mahavirj/esp32-examples/tree/main/lms_ota>
- NIST SP 800-208, Recommendation for Stateful Hash-Based Signature Schemes: <https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-208.pdf>
- NIST IR 8547, Transition to Post-Quantum Cryptography Standards: <https://csrc.nist.gov/pubs/ir/8547/final>
- BSI TR-02102-1, Cryptographic Mechanisms: Recommendations and Key Lengths (section 5.3.4): <https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-1.html>
- ANSSI views on the Post-Quantum Cryptography transition, 2023 follow up: <https://messervices.cyber.gouv.fr/guides/en-follow-position-paper-post-quantum-cryptography>
- NSA, CNSA 2.0 FAQ: <https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF>
- RFC 8554, Leighton-Micali Hash-Based Signatures: <https://www.rfc-editor.org/rfc/rfc8554>
- RFC 10033, Hash-Based Signatures: State and Backup Management: <https://www.rfc-editor.org/rfc/rfc10033>
- Cisco hash-sigs, the reference implementation used for signing: <https://github.com/cisco/hash-sigs>
- ESP Emulator: <https://github.com/espressif/esp-emulator>
