> curl -v -s 'http://localhost:8080/rest/testanswer?question=What%20is%20my%20favourite%20show?&answer=Wentworth'

> Trying ::1...
> Connected to localhost (::1) port 8080 (#0)
> GET /rest/testanswer?question=What is my favourite show right now?&answer=Wentworth HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
>  
> HTTP/1.1 400 Unknown Version
> Content-Length: 0
> Connection: close
> Server: Jetty(9.3.11.v20160721)
>  
> Closing connection 0
> Naelins-MBP:cst438-QuestionsAnswers naelin$ curl -v -s 'http://localhost:8080/rest/testanswer?question=What%20is%20my%20favourite%20show?&answer=Wentworth'

> Trying ::1...
> Connected to localhost (::1) port 8080 (#0)
> GET /rest/testanswer?question=What%20is%20my%20favourite%20show?&answer=Wentworth HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
>  
> HTTP/1.1 200 OK
> Date: Tue, 13 Sep 2016 00:18:29 GMT
> Content-Type: text/plain
> Content-Length: 66
> Server: Jetty(9.3.11.v20160721)

> 'Wentworth' is the correct answer to 'What is my favourite show?'
> Connection #0 to host localhost left intact

curl -v -s 'http://localhost:8080/rest/randomquestion'
  Trying ::1...
Connected to localhost (::1) port 8080 (#0)
GET /rest/randomquestion HTTP/1.1
Host: localhost:8080
User-Agent: curl/7.43.0
Accept: */*
 
HTTP/1.1 200 OK
Date: Tue, 13 Sep 2016 00:25:08 GMT
Content-Type: text/plain
Content-Length: 55
Server: Jetty(9.3.11.v20160721)
 
Connection #0 to host localhost left intact
Answer this question with a Linux command: Who are you?