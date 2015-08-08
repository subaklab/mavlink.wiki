# 2종류
 * Enum
    * const 사용하기
    * header 파일이라 어떻게 go에서 풀어낼 수 있을까?

```golang
type Type int

    const ( 
       One Type = 1 << iota // 1
       Two Type // 2 (i.e. 1 << 1)
       Three Type // 4 (i.e 1 << 2)
    )
```

 * Message
    * 직렬화해서 보냄
    * gbob 사용하면 Go끼리 잘 받음. 다른 언어에서 문제 생김
    * 다른 언어와 테스트 가능한지 확인하는 방법

# Naming
 * enum
   * enum_xxx
 * message
   * msg_xxxxx

# Go Comment
 * 파일 시작
```golang
// Copyright 2009 The Go Authors. All rights reserved.
// Use of this source code is governed by a BSD-style
// license that can be found in the LICENSE file.
```
 * 함수 위
```golang
// FormatUint returns the string representation of i in the given base,
// for 2 <= base <= 36. The result uses the lower-case letters 'a' to 'z'
// for digit values >= 10.
```
