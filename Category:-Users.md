## 2. USERS

### getGuestInfo
Get a user's public facing information
```javascript
airbnb.getGuestInfo(2348485493)
// returns public info about user (JSON)
```
### getOwnUserInfo
Obtain user data for the logged in account
```javascript
airbnb.getOwnUserInfo(token)
// returns private info about user (JSON)
```