# Subsystem: modules__kyber_kyber_py_modules

## modules/_kyber/kyber_py/modules/__init__.py
- Layer: utility
- Language: py

## modules/_kyber/kyber_py/modules/modules.py
- Doc: encode: Encode every element of a matrix into bytes and concatenate
- Layer: utility
- Language: py
- Symbols:
  - `Matrix` (class, line 6) `class Matrix(GenericMatrix)`
  - `Vector` (class, line 54) `class Vector(Matrix)`
  - `Module` (class, line 59) `class Module(GenericModule)`
  - `__init__` (method, line 7) `def __init__(self, parent, matrix_data, transpose)`
  - `encode` (method, line 10) `def encode(self, d)`
  - `compress` (method, line 20) `def compress(self, d)`
  - `decompress` (method, line 29) `def decompress(self, d)`
  - `to_ntt` (method, line 39) `def to_ntt(self)`
  - `from_ntt` (method, line 46) `def from_ntt(self)`
  - `__init__` (method, line 55) `def __init__(self, parent, vector_elements)`
  - `__init__` (method, line 60) `def __init__(self)`
  - `__call__` (method, line 64) `def __call__(self, matrix_elements, transpose)`
  - `vector` (method, line 72) `def vector(self, elements)`
  - `decode_vector` (method, line 80) `def decode_vector(self, input_bytes, k, d, is_ntt)`
- Depends on: [`modules/_kyber/kyber_py/modules/modules_generic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/modules/modules_generic.py), [`modules/_kyber/kyber_py/polynomials/polynomials.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/polynomials/polynomials.py)
- Imported by: [`modules/_kyber/kyber_py/kyber/kyber.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/kyber/kyber.py), [`modules/_kyber/kyber_py/ml_kem/ml_kem.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/ml_kem/ml_kem.py)

## modules/_kyber/kyber_py/modules/modules_generic.py
- Doc: dim: Return the dimensions of the matrix with m rows and n columns
- Layer: utility
- Language: py
- Symbols:
  - `GenericMatrix` (class, line 1) `class GenericMatrix`
  - `GenericModule` (class, line 176) `class GenericModule`
  - `__init__` (method, line 2) `def __init__(self, parent, matrix_data, transpose)`
  - `dim` (method, line 9) `def dim(self)`
  - `_check_dimensions` (method, line 22) `def _check_dimensions(self)`
  - `transpose` (method, line 28) `def transpose(self)`
  - `transpose_self` (method, line 34) `def transpose_self(self)`
  - `reduce_coefficients` (method, line 43) `def reduce_coefficients(self)`
  - `__getitem__` (method, line 53) `def __getitem__(self, idx)`
  - `__eq__` (method, line 65) `def __eq__(self, other)`
  - `__neg__` (method, line 73) `def __neg__(self)`
  - `__add__` (method, line 83) `def __add__(self, other)`
  - `__iadd__` (method, line 97) `def __iadd__(self, other)`
  - `__sub__` (method, line 101) `def __sub__(self, other)`
  - `__isub__` (method, line 115) `def __isub__(self, other)`
  - `__matmul__` (method, line 119) `def __matmul__(self, other)`
  - `dot` (method, line 143) `def dot(self, other)`
  - `__repr__` (method, line 153) `def __repr__(self)`
  - `__init__` (method, line 177) `def __init__(self, ring)`
  - `random_element` (method, line 184) `def random_element(self, m, n)`
  - `__repr__` (method, line 197) `def __repr__(self)`
  - `__str__` (method, line 200) `def __str__(self)`
  - `__call__` (method, line 203) `def __call__(self, matrix_elements, transpose)`
  - `vector` (method, line 233) `def vector(self, elements)`
- Imported by: [`modules/_kyber/kyber_py/modules/modules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/_kyber/kyber_py/modules/modules.py)
