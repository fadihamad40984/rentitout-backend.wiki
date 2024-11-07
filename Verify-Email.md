## verify email when user singup:

 **request<br>**
```javascript
axios({
  method: 'post',
  url: 'http://localhost:3000/api/users/verify-email',
  data: {
      "email": "cefadihamad2004@gmail.com",
      "verification_code": "c87b2385376c14eb7f1c24bd3686966c"
  }
});
```

 **response<br>**
```json


```