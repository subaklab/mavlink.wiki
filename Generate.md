# 2종류
 * Enum
    * const 사용하기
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
