# Subsystem: drbg

## modules/_kyber/kyber_py/drbg/__init__.py
- Layer: utility
- Language: py

## modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py
- Doc: random_bytes: Generate pseudorandom bytes without a generating function
- Layer: utility
- Language: py
- Symbols:
  - `AES256_CTR_DRBG` (class, line 7) `class AES256_CTR_DRBG`
  - `__init__` (method, line 8) `def __init__(self, seed, personalization)`
  - `__check_entropy_input` (method, line 35) `def __check_entropy_input(self, entropy_input)`
  - `__instantiate` (method, line 49) `def __instantiate(self, personalization)`
  - `__increment_counter` (method, line 69) `def __increment_counter(self)`
  - `__ctr_drbg_update` (method, line 77) `def __ctr_drbg_update(self, provided_data)`
  - `random_bytes` (method, line 100) `def random_bytes(self, num_bytes, additional)`
- Imported by: [`modules/_kyber/kyber_py/kyber/kyber.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py), [`modules/_kyber/kyber_py/ml_kem/ml_kem.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py)
