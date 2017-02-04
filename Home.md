Welcome to the chef-solo wiki!
#chef-solo 초기화는 knife solo prepare 를 이용해서 사용가능하다.
```
knife solo prepare [id]@[ip]
```

knife solo prepare 로 초기화한 node 는  nodes directory 에 json 파일로 생성된다.
```
{
  "run_list": [
  ],
  "automatic": {
    "ipaddress": "52.231.201.98"
  }
}

```
```
knife solo cook $1
```