# User API
## Description

- API cho trang user.
- <b>Token sau khi có được sẽ gửi kèm trong header của request theo dạng `Authentication: Bearer <token>`</b>

## Host: <b> http://167.179.80.90:3004/ </b>

### BASE RESPONSE (cho tất cả API)

| Field Name    | Type   | Description  |
| ------------- |--------| -----|
| returnCode    | Integer| Kết quả gọi API |
| returnMessage | String | Kết quả gọi API (dạng message)|
| data          | Object | Nếu gọi API thành công, dữ liệu trả về sẽ nằm trong <b>data</b>|

## <b> ** Luôn luôn check returnCode, API chỉ call thành công khi `returnCode = 1` !!!</b>

## 1. Api LOGIN
<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/login</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| email   | String | email cuả user|
| password   | String | password|
| type   | Integer | Loại user <b>`(1 : NGƯỜI DẠY; 2 : NGƯỜI HỌC)`</b>|

### Data Object Response

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| token    | String   | token sau khi login thành công |
| user   | UserEntity | Thông tin về user|

### <b>`UserEntity`</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| email    | String   | email cuả user |
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| address| String | Địa chỉ của user|
| avatar| String | Ảnh đại diện của user|
| type| Integer | Loại user <b>`(1 : NGƯỜI DẠY; 2 : NGƯỜI HỌC)`</b>|
| status| Integer | Trạng Thái Tài Khoản `(0 - Bị Khóa/ 1 - Bình thường)`|


### <b>Example</b>
```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data": {
        "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dHlwZTJAZ21haWwuY29tIiwicm9sZSI6MiwiZXhwIjoxNTcxNDczMTk4LCJpYXQiOjE1NzEzODY3OTh9.b_zWoRoyqiJggdqAKjYeFPFzmKfBClE27qrYPyDho4wAvue6_L_vfUxGdE-YeraGE-XcZSIpNmThV28dFoci0w",
        "user": {
            "email": "naduy.hcmus@gmail.com",
            "fullName": "NGUYEN ANH DUY",
            "phoneNumber": "0948202709",
            "address": "VNG",
            "avatar": "https://www.speakingtigerbooks.com/wp-content/uploads/2017/05/default-avatar.png",
            "status": 1,
            "type": 1
        }
    }
}
```

## 2. API SIGNUP

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/signup</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| email      | String | email cuả user|
| password   | String | password|
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| address| String | Địa chỉ của user|
| type      | Integer | Loại user <b>`(1 : NGƯỜI DẠY; 2 : NGƯỜI HỌC)`</b>|

- <b>Khi đăng ký thành công, response trả về giống với api Đăng Nhập => tự động đăng nhập người dùng với thông tin response.</b>

## 3. API TEACHER 

<ul>
      <li>Protocol: HTTP</li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Description| Response|
| -----------|-----------|--------|--------|
| GET | `/public/teachers`| Get all teacher| List`<TeacherEntity>`|
| GET |`/public/teachers/{email}`| Get 1 teacher with {email}|`TeacherEntity`|

### TeacherEntity
| Field Name |Type    | Description|
| -----------|--------|------------|
| email      | String | email cuả user|
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| address| String | Địa chỉ của user|
| avatar      | String | Link ảnh đại diện|
| pricePerHour      | Long| giá trên giờ|
| canTeachingPlaces      | List`<String>` | Các địa chỉ có thể dạy|
| selfDescription      | String | Tự giới thiệu|
| skills      |  List`<String>`  | Các tag kỹ năng|
| rating      | Float| Điểm đánh giá|

### Example
```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": {
        "tutors": [
            {
                "fullName": "ADMIN",
                "phoneNumber": "0123456789",
                "avatar": "https://www.speakingtigerbooks.com/wp-content/uploads/2017/05/default-avatar.png",
                "email": "admin2@gmail.com",
                "pricePerHour": 35000,
                "canTeachingPlaces": [
                    "Q5",
                    "Q3",
                    "Q10"
                ],
                "selfDescription": "test",
                "skills": [
                    "Python"
                ],
                "rating": 3.5,
                "updDate": "2019-12-16T04:29:10.000Z"
            },
            {
                "fullName": "ADMIN",
                "phoneNumber": "0123456789",
                "avatar": "https://www.speakingtigerbooks.com/wp-content/uploads/2017/05/default-avatar.png",
                "email": "admin3@gmail.com",
                "pricePerHour": 55000,
                "canTeachingPlaces": [
                    "Q1"
                ],
                "selfDescription": "test",
                "skills": [
                    "C++",
                    "Math",
                    "Physic"
                ],
                "rating": 4.8,
                "updDate": "2019-12-16T04:29:09.000Z"
            }
        ]
    }
}
```

## 4. API SKILL 

<ul>
      <li>Protocol: HTTP</li>
      <li>Content-type: application/json</li>
      <li>Method: GET</li>
      <li>Path: <b>/public/skills</b></li>
</ul>

### SkillEntity
| Field Name |Type    | Description|
| -----------|--------|------------|
| skillID      | Integer | ID cuả skill|
| skillName   | String | tên của skill|

### Example
```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": {
        "skills": [
            {
                "skillID": 1,
                "skillName": "C#"
            },
            {
                "skillID": 2,
                "skillName": "Java"
            },
            {
                "skillID": 3,
                "skillName": "Math"
            }
        ]
    }
}
```

## 5. API UPDATE INFO TEACHER

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/private/teachers/{email}</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| address| String | Địa chỉ của user|
| avatar| String | Ảnh đại diện của user|
| pricePerHour| Long | Giá dạy theo giờ|
| skills| List`<String>` | Kỹ năng|
| canTeachingPlaces| List`<String>` | Địa điểm có thể dạy|
| selfDescription| String | Giới thiệu bản thân|

- <b>Dữ liệu gửi đi theo kiểu FormData do có chứa File</b>

## 6. API UPDATE INFO STUDENT

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/private/students/{email}</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| address| String | Địa chỉ của user|
| avatar| String | Ảnh đại diện của user|

- <b>Dữ liệu gửi đi theo kiểu FormData do có chứa File</b>

## 7. API CHANGE PASSWORD

<ul>
      <li>Protocol: HTTP</li>
      <li>NGƯỜI DẠY: <code>/private/teachers/changepassword/{email}</code></li>
      <li>NGƯỜI HỌC: <code>/private/students/changepassword/{email}</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| oldPassword   | String | Mật khẩu cũ|
| newPassword| String | Mật khẩu mới|