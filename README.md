# blood_mnemonic

BIP39 mnemonic and seed implementation for Blood, with the official 2048-word English wordlist embedded.

## Install

```
blood pkg add github:SamiAhmed7777/blood_mnemonic@v0.1.0
```

## API

```blood
@derive(Copy) pub enum Error {
    InvalidEntropyLength { len: u64 },
    InvalidWordCount { count: u64 },
    UnknownWord { at: u64 },
    BadChecksum,
}

pub fn word_count() -> u64
pub fn word_at(index: u64) -> Option<str>
pub fn entropy_to_mnemonic(entropy: [u8]) -> str fails { Error }
pub fn mnemonic_to_entropy(s: str) -> Vec<u8> fails { Error }
pub fn validate_mnemonic(s: str) -> bool
pub fn mnemonic_to_seed(s: str, passphrase: str) -> [u8; 64]
```

`entropy_to_mnemonic` accepts 16/20/24/28/32 bytes and produces 12/15/18/21/24 words. `mnemonic_to_entropy` validates word membership, word count and the SHA256 checksum before returning the entropy. `mnemonic_to_seed` runs PBKDF2-HMAC-SHA512 with 2048 iterations, password = mnemonic sentence, salt = `"mnemonic"` + passphrase.

## Test vectors

- All 24 official English BIP39 test vectors from `trezor/python-mnemonic` (`vectors.json`): entropy -> mnemonic -> entropy and mnemonic -> seed with passphrase `TREZOR`.
- Empty-passphrase seed for the `abandon ... about` vector, cross-computed with Python `hashlib.pbkdf2_hmac("sha512", ...)`.
- Round-trip generate -> parse for 12/15/18/21/24-word lengths using deterministic entropies, cross-checked against an independent Python BIP39 encoder.
- Invalid cases: bad checksum, unknown word, wrong word count, wrong entropy length.

## Honest scope

Does NOT do yet: wordlists other than English (no Japanese, Spanish, etc.); Unicode NFKD normalization (ASCII input is assumed, so non-ASCII passphrases are hashed as their UTF-8 bytes rather than normalized); mnemonic generation from random entropy (the caller supplies entropy); BIP32/BIP44 derivation; checksum error correction or nearest-word suggestions; any language detection. Multiple spaces are tolerated as separators, but non-space whitespace (tabs/newlines) is not treated as a word separator.
