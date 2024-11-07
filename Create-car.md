## add new car to rent it :

 **request<br>**
```javascript
axios({
  method: 'post',
  url: 'http://localhost:3000/api/cars/create',
  data: {
        "Name": "BMW x8",
        "Model": "2023",
        "Rent-Price": 140,
        "availability": true,
        "Image": "new_image_url_here"
      
  }
});
```

 **response<br>**
```json


```