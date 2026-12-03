```mermaid
flowchart TD

classDef goroot fill:#1D4,color:white
classDef cgofiles fill:#D52,color:white
classDef vendored fill:#D90,color:white
classDef buildErrs fill:#C10,color:white

1[github.com/igoroutine-courses/microservices.ecommerce.cart/cmd/app]
click 1 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/cmd/app"
1 --> 2
1 --> 3

4[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/adapter/loms/grpc]
click 4 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/adapter/loms/grpc"
4 --> 5
4 --> 6
4 --> 7

8[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/adapter/product/grpc]
click 8 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/adapter/product/grpc"
8 --> 5
8 --> 9

10[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/adapter/stock/grpc]
click 10 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/adapter/stock/grpc"
10 --> 5
10 --> 6
10 --> 11

2[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/app]
click 2 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/app"
2 --> 4
2 --> 8
2 --> 10
2 --> 3
2 --> 12
2 --> 13
2 --> 14
2 --> 15
2 --> 16
2 --> 17
2 --> 18

3[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/config]
click 3 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/config"

12[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/controller/cart]
click 12 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/controller/cart"
12 --> 5
12 --> 6
12 --> 18

5[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/controller/converter]
click 5 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/controller/converter"
5 --> 6
5 --> 18

6[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/entity]
click 6 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/entity"

13[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/cart]
click 13 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/cart"
13 --> 6
13 --> 19
13 --> 15

19[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/cart/sqlc]
click 19 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/cart/sqlc"

14[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/checkout]
click 14 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/checkout"
14 --> 6
14 --> 20
14 --> 15

20[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/checkout/sqlc]
click 20 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/checkout/sqlc"

15[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/transactor]
click 15 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/repository/transactor"

16[github.com/igoroutine-courses/microservices.ecommerce.cart/internal/usecase/cart]
click 16 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/internal/usecase/cart"
16 --> 6
16 --> 9

17[github.com/igoroutine-courses/microservices.ecommerce.cart/migrations]
click 17 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.cart/migrations"

21[github.com/igoroutine-courses/microservices.ecommerce.gateway/cmd/app]
click 21 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.gateway/cmd/app"
21 --> 22
21 --> 23
21 --> 24

25[github.com/igoroutine-courses/microservices.ecommerce.gateway/docs]
click 25 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.gateway/docs"

22[github.com/igoroutine-courses/microservices.ecommerce.gateway/internal/adapter]
click 22 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.gateway/internal/adapter"
22 --> 24
22 --> 18
22 --> 7
22 --> 9
22 --> 11
22 --> 26

23[github.com/igoroutine-courses/microservices.ecommerce.gateway/internal/config]
click 23 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.gateway/internal/config"

24[github.com/igoroutine-courses/microservices.ecommerce.gateway/internal/httpapi]
click 24 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.gateway/internal/httpapi"
24 --> 25

27[github.com/igoroutine-courses/microservices.ecommerce.loms/cmd/app]
click 27 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/cmd/app"
27 --> 28
27 --> 29

30[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/adapter/billing/grpc]
click 30 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/adapter/billing/grpc"
30 --> 31
30 --> 32
30 --> 33

34[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/adapter/notifier/kafka]
click 34 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/adapter/notifier/kafka"
34 --> 32

28[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/app]
click 28 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/app"
28 --> 30
28 --> 34
28 --> 29
28 --> 35
28 --> 36
28 --> 37
28 --> 38
28 --> 39
28 --> 40
28 --> 41
28 --> 42
28 --> 43
28 --> 44
28 --> 45
28 --> 46
28 --> 47
28 --> 7
28 --> 9
28 --> 11

29[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/config]
click 29 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/config"

31[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/controller/converter]
click 31 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/controller/converter"
31 --> 32
31 --> 33
31 --> 7
31 --> 9
31 --> 26

35[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/controller/order]
click 35 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/controller/order"
35 --> 31
35 --> 32
35 --> 7

36[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/controller/product]
click 36 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/controller/product"
36 --> 31
36 --> 32
36 --> 9

37[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/controller/stocks]
click 37 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/controller/stocks"
37 --> 31
37 --> 32
37 --> 11

32[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/entity]
click 32 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/entity"

38[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/outbox]
click 38 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/outbox"
38 --> 29
38 --> 40

39[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/order]
click 39 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/order"
39 --> 32
39 --> 48
39 --> 43

48[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/order/sqlc]
click 48 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/order/sqlc"

40[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/outbox]
click 40 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/outbox"
40 --> 49
40 --> 43

49[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/outbox/sqlc]
click 49 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/outbox/sqlc"

41[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/product]
click 41 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/product"
41 --> 32
41 --> 50
41 --> 43

50[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/product/sqlc]
click 50 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/product/sqlc"

42[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/stocks]
click 42 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/stocks"
42 --> 32
42 --> 51
42 --> 43

51[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/stocks/sqlc]
click 51 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/stocks/sqlc"

43[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/transactor]
click 43 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/repository/transactor"

44[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/usecase/order]
click 44 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/usecase/order"
44 --> 32
44 --> 40

45[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/usecase/product]
click 45 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/usecase/product"
45 --> 32

46[github.com/igoroutine-courses/microservices.ecommerce.loms/internal/usecase/stocks]
click 46 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/internal/usecase/stocks"
46 --> 32

47[github.com/igoroutine-courses/microservices.ecommerce.loms/migrations]
click 47 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.loms/migrations"

52[github.com/igoroutine-courses/microservices.ecommerce.notifier/cmd/app]
click 52 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/cmd/app"
52 --> 53
52 --> 54

55[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/adapter/telegram]
click 55 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/adapter/telegram"

53[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/app]
click 53 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/app"
53 --> 55
53 --> 54
53 --> 56
53 --> 57
53 --> 58
53 --> 59
53 --> 60
53 --> 61
53 --> 62
53 --> 63
53 --> 26

54[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/config]
click 54 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/config"

56[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/consumer/kafka]
click 56 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/consumer/kafka"
56 --> 64

65[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/controller/converter]
click 65 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/controller/converter"
65 --> 64
65 --> 26

57[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/controller/notification]
click 57 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/controller/notification"
57 --> 65
57 --> 64
57 --> 26

64[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/entity]
click 64 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/entity"

58[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/inbox]
click 58 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/inbox"
58 --> 54
58 --> 64
58 --> 60

59[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/binding]
click 59 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/binding"
59 --> 64
59 --> 66

66[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/binding/sqlc]
click 66 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/binding/sqlc"

60[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/inbox]
click 60 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/inbox"
60 --> 64
60 --> 67
60 --> 61

67[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/inbox/sqlc]
click 67 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/inbox/sqlc"

61[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/transactor]
click 61 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/repository/transactor"

62[github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/usecase/notification]
click 62 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/internal/usecase/notification"
62 --> 64
62 --> 60

63[github.com/igoroutine-courses/microservices.ecommerce.notifier/migrations]
click 63 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.notifier/migrations"

33[github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/billing/api/billing/v1]
click 33 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/billing/api/billing/v1"

18[github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/cart/api/cart/v1]
click 18 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/cart/api/cart/v1"

7[github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/loms/api/loms/v1]
click 7 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/loms/api/loms/v1"

9[github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/loms/api/product/v1]
click 9 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/loms/api/product/v1"

11[github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/loms/api/stocks/v1]
click 11 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/loms/api/stocks/v1"

26[github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/notifier/api/v1]
click 26 href "https://godoc.org/github.com/igoroutine-courses/microservices.ecommerce.pkg/generated/notifier/api/v1"

```
