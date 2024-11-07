## rent a car:

 **request<br>**
```javascript
axios({
  method: 'post',
  url: 'http://localhost:3000/api/rentals',
  data: {
       "Car_Id": 14,
       "renter_id": 34,
       "start_date": "2024-10-01",
       "end_date": "2024-10-05",
       "rental_duration": 5,  
       "rental_method": "pickup"
  }
});
```

 **response<br>**
```json


```