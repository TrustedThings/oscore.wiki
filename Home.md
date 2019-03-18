Welcome to the ace-rs-mgos wiki!

## Installation

### wolfSSL
```
git clone https://github.com/wolfSSL/wolfssl.git && cd wolfssl
sh autogen.sh
./configure --enable-aesccm --enable-hkdf --with-cryptoauthlib="/home/pi/cryptoauthlib/" C_EXTRA_FLAGS="-DWOLFSSL_PUBLIC_MP"
make
```

### CryptoAuthLib
```
git clone https://github.com/MicrochipTech/cryptoauthlib.git && cd cryptoauthlib/lib
cmake . -DATCA_HAL_I2C=ON -DATCA_BUILD_SHARED_LIBS=OFF
make
```

## Troubleshooting

### Undefined reference to __fpclassify
```
libtinycbor.so: undefined reference to `__fpclassify'
```
* Make sure that you compiled *tinycbor* with GCC >= 5




