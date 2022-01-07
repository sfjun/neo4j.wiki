== 조회
>
CALL apoc.es.query("localhost","트윗","타입",null,{
  query: { match: {이름: "홍길도"} }
})
YIELD value
UNWIND value.hits.hits AS hit
RETURN hit;


>
CALL apoc.es.get("localhost","트윗","타입", "QHGPKH4BUimXH8jzaD87",null,null)

== 업데이트
>
call apoc.es.post("localhost","트윗","타입",null,{이름:"횽길동"})


