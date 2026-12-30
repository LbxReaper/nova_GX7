# GX7 firmware AES key (v1.3)

This page records the AES key recovered during the analysis of the **original Panasonic Lumix DMC-GX7 firmware v1.3**. It is published to make the firmware analysis reproducible.

## Key

```text
D880DD84CAC9604DC92A5D576EF10EC4
```

- Algorithm: 5-round AES-128-CBC
- Target: original Panasonic Lumix DMC-GX7 (2013)
- Firmware version: v1.3
- Firmware SHA-256: `40aa16071acd27f47de1795b8c0ec45c09e3e00de8b106330332841eae0744d4`
- Key SHA-256 fingerprint: `69506d675f86731a0ea3539119778f524671da1eb0d6948c628ce1effb5a13ab`

## Recovery and verification

The 16-byte value was read from the supplied 8 MiB RAM capture at RAM offset `0x59D918` (CPU address `0x8059D918`). The same value was independently found in the decrypted `program` partition at file offset `0x59D834`. Its SHA-256 matches the fingerprint above.

Using this key with the per-partition IVs, all six encrypted partitions of the GX7 v1.3 update were decrypted successfully. Each plaintext SHA-256 matched the digest stored in the firmware directory:

| Partition | Plaintext SHA-256 |
|---|---|
| `program` | `ed7e3bd225b1bf33db0dbfcdc87ecebf2a4677ccd50ebce2b82b17ea4e00031d` |
| `guires` | `5cf0fb5e227d88a21fbb01153be06debc00328cfab0260bd2a2920dd56ba6b1d` |
| `program2` | `d69dc54509e350e5dd2df8b2b2a222bf438ee7241f10ab474a41968241c95d1f` |
| `armcode` | `0aefa8309663364c481e81c314380722efdd4f9c5f10782e35d03aadb2cc4c98` |
| `other` | `a2368124c44360d805968200249bd0f20172748a4b410ab6c2ae7454b2b07454` |
| `eep` | `18afd80575e6e294f85221fd6438b50a25938fff9f4a2792bfbbbf750df75bf8` |

The RAM capture used for this recovery has SHA-256 `0cb1a8b55fd6975d95b67ecebfcbb91cba354f46500ad5dab5de6783fcc1b47a`. The acquisition procedure is documented in [GX7_RAM_DUMP.md](GX7_RAM_DUMP.md).

## Key scope and limitations

The key is confirmed for the GX7 v1.3 firmware image identified above. It appears as a constant in the firmware image. That is consistent with a model/firmware-level key rather than a key derived from an individual camera serial number.

However, the recovery and full six-partition verification were performed using one GX7 unit and firmware v1.3. A second camera and other GX7 firmware versions have not been independently tested. Cross-unit and cross-version reuse is therefore plausible, but not proven by this work.

The key enables decryption and static analysis of the encrypted firmware partitions. It is **not** Panasonic’s private firmware-signing key and does not, by itself, allow modified firmware to be signed, installed or booted.

This repository does not distribute Panasonic firmware binaries, RAM captures or decrypted firmware partition images. Publishing the key does not change the copyright status of the underlying firmware.
