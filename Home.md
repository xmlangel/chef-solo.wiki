Welcome to the chef-solo wiki!

#chef-solo 초기화는 knife solo prepare 를 이용해서 사용가능하다.

다만, ssh 를 통해 접속가능하고, sudo user 로 접근이 가능하게 셋팅후 작업해야 한다.

```
knife solo prepare [id]@[ip]
```

# knife solo prepare 로 초기화한 node 는  nodes directory 에 json 파일로 생성된다.
```
{
  "run_list": [
  ],
  "automatic": {
    "ipaddress": "52.231.201.98"
  }
}
```
아래와같은 형식으로 run_list 항목에 해당 레시피드를 추가해준후 knife solo cook 을 통해 해당노드에 실행이 가능하게 할 수 있다.

```
{
  "run_list": [
	"recipe[hello]", "recipe[chef-solo]"
  ],
  "automatic": {
    "ipaddress": "52.231.201.98"
  }
}
```
```
knife solo cook $1
```