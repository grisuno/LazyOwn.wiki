# Subsystem: kyber

## modules/_kyber/kyber_py/kyber/__init__.py
- Layer: utility
- Language: py
- Depends on: [`modules/_kyber/kyber_py/kyber/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/default_parameters.py)

## modules/_kyber/kyber_py/kyber/default_parameters.py
- Layer: utility
- Language: py
- Depends on: [`modules/_kyber/kyber_py/kyber/kyber.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py)
- Imported by: [`modules/_kyber/kyber_py/kyber/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/__init__.py)

## modules/_kyber/kyber_py/kyber/kyber.py
- Doc: set_drbg_seed: Change entropy source to a DRBG and seed it with provided value.
- Layer: utility
- Language: py
- Symbols:
  - `Kyber` (class, line 7) `class Kyber`
  - `__init__` (method, line 8) `def __init__(self, parameter_set)`
  - `set_drbg_seed` (method, line 27) `def set_drbg_seed(self, seed)`
  - `_xof` (method, line 54) `def _xof(bytes32, i, j)`
  - `_h` (method, line 76) `def _h(input_bytes)`
  - `_g` (method, line 83) `def _g(input_bytes)`
  - `_prf` (method, line 91) `def _prf(s, b, length)`
  - `_kdf` (method, line 103) `def _kdf(input_bytes, length)`
  - `_generate_error_vector` (method, line 109) `def _generate_error_vector(self, sigma, eta, N)`
  - `_generate_polynomial` (method, line 122) `def _generate_polynomial(self, sigma, eta, N)`
  - `_generate_matrix_from_seed` (method, line 131) `def _generate_matrix_from_seed(self, rho, transpose)`
  - `_cpapke_keygen` (method, line 148) `def _cpapke_keygen(self)`
  - `_cpapke_enc` (method, line 188) `def _cpapke_enc(self, pk, m, coins)`
  - `_cpapke_dec` (method, line 235) `def _cpapke_dec(self, sk, c)`
  - `keygen` (method, line 266) `def keygen(self)`
  - `encaps` (method, line 287) `def encaps(self, pk, key_length)`
  - `_unpack_secret_key` (method, line 320) `def _unpack_secret_key(self, sk)`
  - `decaps` (method, line 335) `def decaps(self, sk, c, key_length)`
- Depends on: [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py), [`modules/_kyber/kyber_py/modules/modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/modules/modules.py)
- Imported by: [`modules/_kyber/kyber_py/kyber/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/default_parameters.py)
