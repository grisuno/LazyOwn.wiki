# modules/_kyber/kyber_py/ml_kem

*Community 16 | 12 files | cohesion 0.93*

## Definition

This community groups 12 file(s) rooted at `modules/_kyber/kyber_py/ml_kem` with dominant language py (cohesion 0.93). Central symbols: `AES256_CTR_DRBG`, `GenericMatrix`, `GenericModule`, `GenericPolynomial`, `GenericPolynomialRing`, `Kyber`, `ML_KEM`, `Matrix`. Core file: [`modules/_kyber/kyber_py/polynomials/polynomials_generic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/polynomials/polynomials_generic.py) (33 symbols). Documented purpose: The parameters defined in the FIPS 203 document.  Includes the ML-KEM-512, ML-KEM-768, and ML-KEM-1024 parameters and initialised objects with them..

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py) | py | utility | 7 | no |
| [`modules/_kyber/kyber_py/kyber/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/__init__.py) | py | utility | 0 | no |
| [`modules/_kyber/kyber_py/kyber/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/default_parameters.py) | py | utility | 0 | no |
| [`modules/_kyber/kyber_py/kyber/kyber.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py) | py | utility | 18 | no |
| [`modules/_kyber/kyber_py/ml_kem/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/__init__.py) | py | utility | 0 | no |
| [`modules/_kyber/kyber_py/ml_kem/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/default_parameters.py) | py | utility | 0 | yes |
| [`modules/_kyber/kyber_py/ml_kem/ml_kem.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py) | py | utility | 23 | yes |
| [`modules/_kyber/kyber_py/ml_kem/pkcs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/pkcs.py) | py | utility | 8 | yes |
| [`modules/_kyber/kyber_py/modules/modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/modules/modules.py) | py | utility | 14 | no |
| [`modules/_kyber/kyber_py/modules/modules_generic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/modules/modules_generic.py) | py | utility | 24 | no |
| [`modules/_kyber/kyber_py/polynomials/polynomials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/polynomials/polynomials.py) | py | utility | 26 | no |
| [`modules/_kyber/kyber_py/polynomials/polynomials_generic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/polynomials/polynomials_generic.py) | py | utility | 33 | no |

## Key Symbols

- `AES256_CTR_DRBG` (class, [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py:7`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py#L7)) `class AES256_CTR_DRBG`
- `__init__` (method, [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py:8`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py#L8)) `def __init__(self, seed, personalization)` - DRBG implementation based on AES-256 CTR following the document NIST SP
- `__check_entropy_input` (method, [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py:35`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py#L35)) `def __check_entropy_input(self, entropy_input)` - If no entropy given, us os.urandom, else
- `__instantiate` (method, [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py:49`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py#L49)) `def __instantiate(self, personalization)` - Combine the input seed and optional personalisation
- `__increment_counter` (method, [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py:69`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py#L69)) `def __increment_counter(self)` - Increment the internal counter of the DRBG
- `__ctr_drbg_update` (method, [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py:77`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py#L77)) `def __ctr_drbg_update(self, provided_data)` - Updates the internal state of the CTR_DRBG using the
- `random_bytes` (method, [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py:100`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py#L100)) `def random_bytes(self, num_bytes, additional)` - Generate pseudorandom bytes without a generating function
- `Kyber` (class, [`modules/_kyber/kyber_py/kyber/kyber.py:7`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L7)) `class Kyber`
- `__init__` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:8`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L8)) `def __init__(self, parameter_set)` - Initialise Kyber with specified lattice parameters.
- `set_drbg_seed` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:27`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L27)) `def set_drbg_seed(self, seed)` - Change entropy source to a DRBG and seed it with provided value.
- `_xof` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:54`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L54)) `def _xof(bytes32, i, j)` - XOF: B^* x B x B -> B*
- `_h` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:76`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L76)) `def _h(input_bytes)` - H: B* -> B^32
- `_g` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:83`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L83)) `def _g(input_bytes)` - G: B* -> B^32 x B^32
- `_prf` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:91`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L91)) `def _prf(s, b, length)` - PRF: B^32 x B -> B^*
- `_kdf` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:103`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L103)) `def _kdf(input_bytes, length)` - KDF: B^* -> B^*
- `_generate_error_vector` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:109`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L109)) `def _generate_error_vector(self, sigma, eta, N)` - Helper function which generates a element in the
- `_generate_polynomial` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:122`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L122)) `def _generate_polynomial(self, sigma, eta, N)` - Helper function which generates a element in the
- `_generate_matrix_from_seed` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:131`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L131)) `def _generate_matrix_from_seed(self, rho, transpose)` - Helper function which generates a matrix of size k x k from a seed `rho`
- `_cpapke_keygen` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:148`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L148)) `def _cpapke_keygen(self)` - Generate a public key and private key.
- `_cpapke_enc` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:188`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L188)) `def _cpapke_enc(self, pk, m, coins)` - Algorithm 5 (Encryption)
- `_cpapke_dec` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:235`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L235)) `def _cpapke_dec(self, sk, c)` - Algorithm 6 (Decryption)
- `keygen` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:266`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L266)) `def keygen(self)` - Generate a public public key and private secret key.
- `encaps` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:287`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L287)) `def encaps(self, pk, key_length)` - Generate a random key, encapsulate it, return both it and ciphertext.
- `_unpack_secret_key` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:320`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L320)) `def _unpack_secret_key(self, sk)` - Extract values from byte encoded secret key:
- `decaps` (method, [`modules/_kyber/kyber_py/kyber/kyber.py:335`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py#L335)) `def decaps(self, sk, c, key_length)` - Decapsulate a key from a ciphertext using a secret key.
- `ML_KEM` (class, [`modules/_kyber/kyber_py/ml_kem/ml_kem.py:13`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py#L13)) `class ML_KEM`
- `__init__` (method, [`modules/_kyber/kyber_py/ml_kem/ml_kem.py:14`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py#L14)) `def __init__(self, params)` - Initialise the ML-KEM with specified lattice parameters.
- `_ek_size` (method, [`modules/_kyber/kyber_py/ml_kem/ml_kem.py:35`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py#L35)) `def _ek_size(self)` - Return the size of the encapsulation key for the selected paramters.
- `_dk_size` (method, [`modules/_kyber/kyber_py/ml_kem/ml_kem.py:43`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py#L43)) `def _dk_size(self)` - Return the size of the decapsulation key for the selected parameters.
- `set_drbg_seed` (method, [`modules/_kyber/kyber_py/ml_kem/ml_kem.py:51`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py#L51)) `def set_drbg_seed(self, seed)` - Change entropy source to a DRBG and seed it with provided value.

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 13
- Cross-boundary resolved imports (EXTRACTED): 3

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- Why do 9 file(s) lack file-level docs (e.g. [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py))? What purpose do they serve?
- What would break if the most connected file in modules/_kyber/kyber_py/ml_kem changed?
- Should modules/_kyber/kyber_py/ml_kem be split, given cohesion 0.93?

## Sources

- [`modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/drbg/aes256_ctr_drbg.py)
- [`modules/_kyber/kyber_py/kyber/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/__init__.py)
- [`modules/_kyber/kyber_py/kyber/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/default_parameters.py)
- [`modules/_kyber/kyber_py/kyber/kyber.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py)
- [`modules/_kyber/kyber_py/ml_kem/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/__init__.py)
- [`modules/_kyber/kyber_py/ml_kem/default_parameters.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/default_parameters.py)
- [`modules/_kyber/kyber_py/ml_kem/ml_kem.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py)
- [`modules/_kyber/kyber_py/ml_kem/pkcs.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/pkcs.py)
- [`modules/_kyber/kyber_py/modules/modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/modules/modules.py)
- [`modules/_kyber/kyber_py/modules/modules_generic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/modules/modules_generic.py)
- [`modules/_kyber/kyber_py/polynomials/polynomials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/polynomials/polynomials.py)
- [`modules/_kyber/kyber_py/polynomials/polynomials_generic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/polynomials/polynomials_generic.py)
