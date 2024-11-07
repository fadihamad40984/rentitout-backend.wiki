## add new user to the platform:

 **request<br>**
```javascript
app.post('http://localhost:3000/api/users/register')
axios({
  method: 'post',
  url: 'http://localhost:3000/api/users/register',
  data: {
  "first_name": "Fadi",
  "last_name": "Hamad",
  "email": "cefadihamad2004@gmail.com",
  "password": "409841319",
  "phone_number": "0592289823",
  "role": "admin"
  }
});
```

 **response<br>**
```json


```
  
