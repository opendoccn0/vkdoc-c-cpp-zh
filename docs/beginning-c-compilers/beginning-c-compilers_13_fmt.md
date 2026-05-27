# 13. Crypto++

Crypto++（也称为 CryptoPP、libcrypto++ 和 libcryptopp）是一个由戴伟编写的跨平台、免费且开源的 C++ 密码学库。

官方网站是 [www.​cryptopp.​com](http://www.cryptopp.com)，截至撰写本文时，最新版本是 Crypto++ Library 8.7（[www.​cryptopp.​com/​cryptopp870.​zip](http://www.cryptopp.com/cryptopp870.zip)）。

该库广泛应用于学术、学生、商业、非商业和开源项目中。该库于 1995 年首次发布，完全支持大多数常见操作系统和平台的 32 位和 64 位架构，包括 Android、Apple（Mac OS X 和 iOS）、BSD、Cygwin、IBM AIX 和 S/390、Linux、MinGW、Solaris、Windows、Windows Phone 和 Windows RT。

支持根据 C++03、C++11 和 C++17 标准进行编译；支持许多编译器和 IDE，包括 Borland Turbo C++、Borland C++ Builder、Clang、CodeWarrior Pro、GCC（包括 Apple 的 GCC）、Intel C++ Compiler (ICC)、Microsoft C/C++ Compiler 和 Sun Studio。特别是，当前版本的 Crypto++ 支持以下编译器和 IDE：

| Visual Studio 2003–2022 |
| --- |
| GCC 3.3–7.2 |
| Apple Clang 4.3–8.3 |
| LLVM Clang 2.9–4.0 |
| C++Builder 2010 |
| Intel C++ Compiler 9–16.0 |
| Sun Studio 12u1–12.5 |
| IBM XL C/C++ 10.0–13.1 |

根据文档，该库涵盖以下算法：

| 算法 | 名称 |
| --- | --- |
| 认证加密方案 | GCM, CCM, EAX |
| 高速流密码 | ChaCha (8/12/20), Panama, Sosemanuk, Salsa20 (8/12/20), XSalsa20 |
| AES 及 AES 候选算法 | AES (Rijndael), RC6, MARS, Twofish, Serpent, CAST-256 |
| 其他分组密码 | ARIA, IDEA, Blowfish, Triple-DES (DES-EDE2 和 DES-EDE3), Camellia, SEED, Kalyna (128/256/512), RC5, SIMON-64 和 SIMON-128, SPECK-64 和 SPECK-128, SM4, Threefish (256/512/1024), Skipjack, SHACAL-2, TEA, XTEA |
| 分组密码模式 | ECB, CBC, CBC 密文窃取 (CTS), CFB, OFB, 计数器模式 (CTR) |
| 消息认证码 | BLAKE2b 和 BLAKE2s, CMAC, CBC-MAC, DMAC, GMAC (GCM), HMAC, Poly1305, SipHash, Two-Track-MAC, VMAC |
| 哈希函数 | BLAKE2b 和 BLAKE2s, Keccak (F1600), SHA-1, SHA-2, SHA-3, Poly1305, SipHash, Tiger, RIPEMD (128, 256, 160, 320), SM3, WHIRLPOOL |
| 公钥密码学 | RSA, DSA, 确定性 DSA (RFC 6979), ElGamal, Nyberg-Rueppel (NR), Rabin-Williams (RW), 基于椭圆曲线的德国数字签名 (ECGDSA), LUC, LUCELG, DLIES (DHAES 变体), ESIGN |
| 公钥系统填充方案 | PKCS#1 v2.0, OAEP, PSS, PSSR, IEEE P1363 EMSA2 和 EMSA5 |
| 密钥协商方案 | Diffie-Hellman (DH), Unified Diffie-Hellman (DH2), Menezes-Qu-Vanstone (MQV), Hashed MQV (HMQV), Fully Hashed MQV (FHMQV), LUCDIF, XTR-DH |
| 椭圆曲线密码学 | ECDSA, 确定性 ECDSA (RFC 6979), ECGDSA, ECNR, ECIES, ECDH, ECMQV |
| 为向后兼容和历史意义保留的不安全或过时算法 | MD2, MD4, MD5, Panama Hash, DES, ARC4, SEAL 3.0, WAKE-OFB, DESX (DES-XEX3), RC2, SAFER, 3-WAY, GOST, SHARK, CAST-128, Square |

该库还包括：
伪随机数生成器 (PRNG)：ANSI X9.17 Appendix C, RandomPool, VIA Padlock, RDRAND, RDSEED, NIST Hash 和 HMAC DRBG
基于密码的密钥派生函数：来自 PKCS#5 的 PBKDF1 和 PBKDF2，来自 PKCS#12 Appendix B 的 PBKDF，来自 RFC 5869 的 HKDF
Shamir 的秘密信息共享方案和 Rabin 的信息分散算法 (IDA)
快速任意精度整数运算 (bignum) 和多项式运算
有限域运算，包括 GF(p) 和 GF(2^{n})
生成和测试素数
有用的非密码学算法
根据 DEFLATE 规范 (RFC 1951) 进行信息压缩/解压缩，支持 gzip (RFC 1952) 和 zlib (RFC 1950) 格式
十六进制、base-32、base-64 和 URL 安全的 base-64 编码和解码
算法校验和：32 位 CRC、CRC-C 和 Adler32
以下操作系统特定组件的包装类（可选）：
Windows、Unix 和 Mac OS 的高分辨率计时器
Berkeley 和 Windows 套接字
Windows 命名管道
`/dev/random`, `/dev/urandom`, `/dev/srandom`
用于 Windows 的 Microsoft 的 CryptGenRandom 和 BCryptGenRandom
常用算法的 x86、x64 (x86-64)、x32 (ILP32)、ARM-32、Aarch32、Aarch64 和 Power8 内核代码
处理器属性的动态检测和代码选择
支持 GCC 和 MSVC 风格的内联汇编，以及 MASM x64
x86、x64 (x86-64) 和 x32 平台实现 MMX、SSE2 和 SSE4 技术
ARM-32、Aarch32 和 Aarch64 平台实现 NEON、ASIMD 和 ARMv8 技术
Power8 使用 NX Crypto Acceleration 提供内核 AES
使用过滤器/管道隐喻，为上述大部分功能提供高级接口
性能测试和验证

## 13.1 使用 MinGW 构建

按照文档中的说明，可以轻松构建该库：

> 通常，您只需打开一个终端，`cd` 到 cryptopp 目录，然后：
> ```
> make
> make test
> sudo make install
> ```
> 上面的命令构建了静态库和 `cryptest.exe` 程序。它还使用了合理的默认标志，通常是 `"-DNDEBUG -g2 -O3 -fPIC"`。如果您想构建共享对象，请执行：
> `make static dynamic cryptest.exe`
> 或者：
> `make libcryptopp.a libcryptopp.so cryptest.exe`

通过以下三个命令，我们依次设置了 MinGW 8.1 编译器可执行文件的路径、MSYS 的路径，并从 MSYS 启动 `bash` shell：

```
G:\>mingw81
G:\>msys
G:\>bash
```

要使用 MinGW 编译器构建该库，请创建 `G:\Users\MinGW\cryptopp870` 文件夹并将存档解压到此目录：

```
bash-3.1$ cd /G/Users/MinGW/cryptopp870
```

```
bash-3.1$ make static dynamic cryptest.exe
```

```
bash-3.1$ make test
. . .
passed    crypto_box_keypair pairwise consistency
passed    crypto_sign, crypto_sign_open, crypto_sign_keypair
passed    crypto_sign_keypair pairwise consistency
All tests passed!
Seed used was 1681125972
Test started at Mon Apr 10 14:26:12 2023
Test ended at Mon Apr 10 14:26:48 2023
bash-3.1$
```

```
bash-3.1$ make install
cp *.h /usr/local/include/cryptopp
chmod u=rw,go=r /usr/local/include/cryptopp/*.h
cp libcryptopp.a /usr/local/lib
chmod u=rw,go=r /usr/local/lib/libcryptopp.a
cp libcryptopp.so /usr/local/lib
chmod u=rwx,go=rx /usr/local/lib/libcryptopp.so
cp cryptest.exe /usr/local/bin
chmod u=rwx,go=rx /usr/local/bin/cryptest.exe
cp TestData/*.dat /usr/local/share/cryptopp/TestData
chmod u=rw,go=r /usr/local/share/cryptopp/TestData/*.dat
cp TestVectors/*.txt /usr/local/share/cryptopp/TestVectors
chmod u=rw,go=r /usr/local/share/cryptopp/TestVectors/*.txt
bash-3.1$
```

## 13.2 使用 Microsoft C/C++ 编译器构建

现在，要使用 Microsoft C/C++ 编译器构建该库，请创建 `G:\Users\MSVC\cryptopp870` 目录并将存档解压到那里：

```
C:\Users\User>X:
```

```
X:\>LaunchBuildEnv.cmd amd64
*****************************************************************
** Enterprise Windows Driver Kit (WDK) build environment
** Version ni_release_svc_prod1.22621.382
*****************************************************************
** Visual Studio 2022 Developer Command Prompt v17.1.5
** Copyright (c) 2022 Microsoft Corporation
*****************************************************************
X:\>
```

```
X:\>cd /d G:\Users\MSVC\cryptopp870
```

```
G:\Users\MSVC\cryptopp870>MSBuild cryptest.sln /p:Configuration=release /p:Platform=x64
. . .
Build succeeded.
0 Warning(s)
0 Error(s)
Time Elapsed 00:04:05.19
G:\Users\MSVC\cryptopp870>
```

## 13.3 示例：AES 实现

CBC 模式下 AES 对称加密算法的实现

```cpp
/*

Crypto++AES.cpp

*/

#include <iostream>

#include <iomanip>

#include "cryptopp/modes.h"

#include "cryptopp/aes.h"

#include "cryptopp/filters.h"

int main(int argc, char* argv[]){

    //密钥和初始向量设置

    //AES 加密使用可变长度的密钥（128 位、196 位或 256 位）。

    //该密钥在通信开始前由双方秘密交换。DEFAULT_KEYLENGTH = 16 字节

    CryptoPP::byte key[CryptoPP::AES::DEFAULT_KEYLENGTH],

        iv[CryptoPP::AES::BLOCKSIZE];

    memset(key, 0x00, CryptoPP::AES::DEFAULT_KEYLENGTH);

    memset(iv, 0x00, CryptoPP::AES::BLOCKSIZE);

    //

    // 字符串和接收器设置

    //

    std::string plaintext = "Now is the time for all good men to come to the aide...";

    std::string ciphertext;

    std::string decryptedtext;

    //

    // 输出明文

    //

    std::cout << "Plain Text (" << plaintext.size() << " bytes)" << std::endl;

    std::cout << plaintext;

    std::cout << std::endl << std::endl;

    //

    // 生成密文

    //

    CryptoPP::AES::Encryption aesEncryption(key,

        CryptoPP::AES::DEFAULT_KEYLENGTH);

    CryptoPP::CBC_Mode_ExternalCipher::Encryption

        cbcEncryption(aesEncryption, iv);

    CryptoPP::StreamTransformationFilter stfEncryptor(cbcEncryption,

        new CryptoPP::StringSink(ciphertext));

    stfEncryptor.Put(reinterpret_cast<const unsigned char*>(plaintext.c_str()), plaintext.length() + 1);

    stfEncryptor.MessageEnd();

    //

    // 输出密文

    //

    std::cout << "Cipher Text (" << ciphertext.size() << " bytes)" << std::endl;

    for (int i = 0; i < ciphertext.size(); i++){

        std::cout << "0x" << std::hex << (0xFF & static_cast<CryptoPP::byte>(ciphertext[i])) << " ";

    }

    std::cout << std::endl << std::endl;

    //

    // 解密

    //

    CryptoPP::AES::Decryption aesDecryption(key,

        CryptoPP::AES::DEFAULT_KEYLENGTH);

    CryptoPP::CBC_Mode_ExternalCipher::Decryption

        cbcDecryption(aesDecryption, iv);

    CryptoPP::StreamTransformationFilter stfDecryptor(cbcDecryption,

        new CryptoPP::StringSink(decryptedtext));

    stfDecryptor.Put(reinterpret_cast<const unsigned char*>(ciphertext.c_str()), ciphertext.size());

    stfDecryptor.MessageEnd();

    //

    // 输出解密后的文本

    //

    std::cout << "Decrypted Text: " << std::endl;

    std::cout << decryptedtext;

    std::cout << std::endl << std::endl;

    return 0;

}
```

现在，我们给出针对不同工具集构建此程序的命令。

### 使用 MinGW 编译器和 MSYS 包

我们提醒您，当在 bash 下使用 `make` `install` 命令通过 MSYS 构建时，头文件和构建完成的库文件会被分别复制（安装）到 MSYS 目录树的 `local/include` 和 `local/lib` 子目录中：

```
G:\>mingw81
G:\>msys
G:\>bash
bash-3.1$ g++ Crypto++AES.cpp -I/local/include -L/local/lib -lcryptopp -o Crypto++AES.exe
```

### 使用 MinGW 编译器但不使用 MSYS 包

如果 MSYS 安装在例如 `E:\Programs\MSYS` 目录下，并且我们没有运行 `bash` shell 模拟器，那么上述头文件和编译库目录必须已经以 Windows 格式设置好：

```
G:\>mingw81
> g++ Crypto++AES.cpp -I"E:\Programs\MSYS\local\include" -L"E:\Programs\MSYS\local\lib" -lcryptopp -o Crypto++AES.exe
```

### 使用 Microsoft C/C++ 编译器

假设头文件位于 `E:\Programs\Include` 目录，且编译好的 `cryptlib.lib` 库与 `Crypto++AES.cpp` 源代码文件位于同一目录：

```
>LaunchBuildEnv.cmd
>vc.bat 64
> set INCLUDE=E:\Programs\Include;%INCLUDE%
> cl Crypto++AES.cpp cryptlib.lib
```

现在让我们运行编译好的程序：

```
bash-3.1$ Crypto++AES.exe
Plain Text (55 bytes)
Now is the time for all good men to come to the aide...
Cipher Text (64 bytes)
0x7f 0xf8 0xb3 0xea 0x8a 0x2 0xb3 0x7a 0x3d 0x28 0x66 0x9c 0x97 0x13 0xa7 0xb3 0xf 0xa2 0x50 0x25 0x80 0xd5 0xd2 0x32 0xce 0xe8 0xa 0x57 0x33 0xef 0x70 0xff 0x48 0xe9 0xe8 0x4 0x98 0xa9 0x4 0xc2 0x5e 0xa7 0xb0 0x40 0x43 0xa1 0xfc 0x23 0xb1 0xa1 0xeb 0x1e 0xb2 0xf6 0x97 0x62 0x70 0xa1 0x81 0xca 0x6e 0x78 0x80 0x90
Decrypted Text:
Now is the time for all good men to come to the aide...
bash-3.1$
```

## 13.4 结论

在本章中，我们展示了如何使用 MinGW 和 Microsoft C/C++ 编译器编译著名的密码学库 Crypto++。

作为该库使用方法的演示，我们给出了一个实现 AES 加密算法的程序示例。