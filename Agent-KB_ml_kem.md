# Subsystem: ml_kem

## modules/_kyber/kyber_py/ml_kem/__init__.py
- Layer: utility
- Language: py
- Depends on: [`modules/_kyber/kyber_py/ml_kem/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/default_parameters.py)
- Imported by: [`modules/beacon_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/beacon_protocol.py)

## modules/_kyber/kyber_py/ml_kem/default_parameters.py
- Doc: The parameters defined in the FIPS 203 document.
- Layer: utility
- Language: py
- Depends on: [`modules/_kyber/kyber_py/ml_kem/ml_kem.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py)
- Imported by: [`modules/_kyber/kyber_py/ml_kem/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/__init__.py), [`modules/_kyber/kyber_py/ml_kem/pkcs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/pkcs.py)

## modules/_kyber/kyber_py/ml_kem/ml_kem.py
- Doc: Implementation of ML-KEM following FIPS 203 https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf
- Layer: utility
- Language: py
- Symbols:
  - `ML_KEM` (class, line 13) `class ML_KEM`
  - `__init__` (method, line 14) `def __init__(self, params)`
  - `_ek_size` (method, line 35) `def _ek_size(self)`
  - `_dk_size` (method, line 43) `def _dk_size(self)`
  - `set_drbg_seed` (method, line 51) `def set_drbg_seed(self, seed)`
  - `_xof` (method, line 78) `def _xof(b, i, j)`
  - `_prf` (method, line 100) `def _prf(eta, s, b)`
  - `_H` (method, line 112) `def _H(s)`
  - `_J` (method, line 119) `def _J(s)`
  - `_G` (method, line 126) `def _G(s)`
  - `_generate_matrix_from_seed` (method, line 133) `def _generate_matrix_from_seed(self, rho, transpose)`
  - `_generate_error_vector` (method, line 153) `def _generate_error_vector(self, sigma, eta, N)`
  - `_generate_polynomial` (method, line 168) `def _generate_polynomial(self, sigma, eta, N)`
  - `_k_pke_keygen` (method, line 179) `def _k_pke_keygen(self, d)`
  - `_k_pke_encrypt` (method, line 215) `def _k_pke_encrypt(self, ek_pke, m, r)`
  - `_k_pke_decrypt` (method, line 267) `def _k_pke_decrypt(self, dk_pke, c)`
  - `_keygen_internal` (method, line 285) `def _keygen_internal(self, d, z)`
  - `keygen` (method, line 300) `def keygen(self)`
  - `key_derive` (method, line 321) `def key_derive(self, seed)`
  - `_encaps_internal` (method, line 341) `def _encaps_internal(self, ek, m)`
  - `encaps` (method, line 367) `def encaps(self, ek)`
  - `_decaps_internal` (method, line 386) `def _decaps_internal(self, dk, c)`
  - `decaps` (method, line 441) `def decaps(self, dk, c)`
- Depends on: [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py), [`modules/_kyber/kyber_py/modules/modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/modules/modules.py), [`modules/_kyber/kyber_py/polynomials/polynomials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/polynomials/polynomials.py)
- Imported by: [`modules/_kyber/kyber_py/ml_kem/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/default_parameters.py)

## modules/_kyber/kyber_py/ml_kem/pkcs.py
- Doc: Import and export of keys to PKCS #8 and SPKI format.
- Layer: utility
- Language: py
- Symbols:
  - `ek_to_der` (function, line 25) `def ek_to_der(kem, ek)`
  - `ek_to_pem` (function, line 49) `def ek_to_pem(kem, ek)`
  - `ek_from_der` (function, line 64) `def ek_from_der(enc_key)`
  - `ek_from_pem` (function, line 95) `def ek_from_pem(enc_key)`
  - `dk_to_der` (function, line 106) `def dk_to_der(kem, dk, seed, form)`
  - `dk_to_pem` (function, line 175) `def dk_to_pem(kem, dk, seed, form)`
  - `dk_from_der` (function, line 203) `def dk_from_der(enc_key)`
  - `dk_from_pem` (function, line 274) `def dk_from_pem(enc_key)`
- Depends on: [`modules/_kyber/kyber_py/ml_kem/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/default_parameters.py)
