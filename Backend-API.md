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
| contracts | List`<ContractEntity>` | Danh sách các hợp đồng dạy|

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

### Request Body & Response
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

### Request Body & Response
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

## 8. API hợp đồng

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/private/contracts/{contractID}`| |Get contract with {contractID}| `ContractEntity`|
| GET |`private/contracts/teacher/{teacherEmail}`|| Get list contract of teacher {teacherEmail}|List`<ContractEntity>`|
| GET |`private/contracts/student/{studentEmail}`|| Get list contract of student {studentEmail}|List`<ContractEntity>`|
| POST| `private/contracts` | ContractEntity| Create new Contract| new `ContractEntity` |
| PUT| `private/contracts/{contractID}`| {status}| Update status for contract {contractID} | updated `ContractEntity`|
| PUT| `private/contracts/review/{contractID}`| {review, rating}| Update review for contract {contractID} | updated `ContractEntity`|
| POST| `private/complaints` | {contractID, content}| Post new complaint about contract {contractID}| updated `ContractEntity` |

### <b>ContractEntity</b>

| Field Name  | Type   | Description  | Note|
| ------------|--------| ------------|------|
| contractID   | Integer | ID của hợp đồng| Ko cần gửi khi tạo|
| teacherEmail   | String | Email người dạy|
| studentEmail| String | Email người học|
| subject| String | Môn học|
| creationDate| String | Ngày tạo hợp đồng|Ko cần gửi khi tạo|
| startDate| String | Ngày bắt đầu|
| endDate   | String | Ngày kết thúc|
| signedPrice   | Long | Giá khi ký hợp đồng|
| totalHour| Integer | Tổng số giờ dạy|
| totalPrice| Long | Tổng giá tiền của hợp đồng|
| review| String | Nhận xét của người học về hợp đồng|Ko cần gửi khi tạo & Có thể null|
| rating| Float | Điểm đánh giá của người học về hợp đồng|Ko cần gửi khi tạo & Có thể null|
| status| Integer | Trạng thái hợp đồng|Ko cần gửi khi tạo|
| complaintContent| String | Khiếu nại của người học về hợp đồng|Ko cần gửi khi tạo & Có thể null|
| complaintStatus| Integer | Trạng thái của khiếu nại|Ko cần gửi khi tạo & Có thể null|

- Các trạng thái có thể có của hợp đồng :
```
0 - HỦY
1 - HOÀN TẤT
2 - ĐANG CHỜ NGƯỜI DẠY ĐỒNG Ý
3 - ĐANG DẠY
```

- Khi người học đăng ký học, người dạy chỉ có thể update trạng thái hợp đồng thành các status:  
```
0 - HỦY (TỪ CHỐI)
3 - ĐANG DẠY (ĐỒNG Ý)
```

- Người học có thể update status thành:
```
0 - HỦY
1 - HOÀN TẤT
```

### Example
```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": [
        {
            "contractID": 2,
            "teacherEmail": "icedestyn@gmail.com",
            "studentEmail": "student2@gmail.com",
            "subject": "Python",
            "creationDate": "2019-12-17",
            "startDate": "2019-12-17",
            "endDate": "2019-12-31",
            "signedPrice": 50000,
            "totalHour": 10,
            "totalPrice": 500000,
            "review": null,
            "rating": null,
            "status": 2,
            "updDate": "2019-12-17 14:25:56",
            "complaintContent": "test",
            "complaintStatus": 2
        },
        {
            "contractID": 3,
            "teacherEmail": "icedestyn@gmail.com",
            "studentEmail": "student2@gmail.com",
            "subject": "Python",
            "creationDate": "2019-12-17",
            "startDate": "2019-12-17",
            "endDate": "2019-12-31",
            "signedPrice": 50000,
            "totalHour": 10,
            "totalPrice": 500000,
            "review": null,
            "rating": null,
            "status": 1,
            "updDate": "2019-12-17 15:05:42",
            "complaintContent": null,
            "complaintStatus": null
        }
    ]
}
```


## 9. API chat

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/private/conversations?teacherEmail={teacherEmail}&studentEmail={studentEmail}`| |Get conversation between teacher & student| `{conversationID : Integer, messages: List<MessageEntity>}`|
| GET |`private/conversations/teacher/{teacherEmail}`|| Get list conversation history of teacher {teacherEmail}|List`<ConversationEntity>`|
| GET |`private/conversations/student/{studentEmail}`|| Get list conversation history of student {studentEmail}|List`<ConversationEntity>`|
| POST| `private/conversations` | MessageEntity| Create new message| List`<MessageEntity>` |

### <b>MessageEntity</b>

| Field Name  | Type   | Description  | Note|
| ------------|--------| ------------|------|
| messageID   | Integer | ID của tin nhắn| Ko cần gửi khi tạo|
| conversationID   | Integer | ID của cuộc trò chuyện|
| sender| Integer | Người gửi tin nhắn `(1 - giáo viên / 2 - học sinh)`| Bằng với field Type của user|
| message| String | Nội dung tin nhắn||
| timestamp| String | Thời gian gửi tin nhắn|Ko cần gửi khi tạo|

### <b>ConversationEntity</b>

| Field Name  | Type   | Description  | 
| ------------|--------| ------------|
| conversationID   | Integer | ID của cuộc trò chuyện|
| fullName| String |  Tên người chat|
| avatar| String | Ảnh đại diện |
| message| String | Tin nhắn gần nhất giữa 2 người|

### Example
```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": [
        {
            "conversationID": 4,
            "fullName": "ADMIN",
            "avatar": "https://www.speakingtigerbooks.com/wp-content/uploads/2017/05/default-avatar.png",
            "message": "as asaaaaaaaaaaaaaaa sada"
        },
        {
            "conversationID": 2,
            "fullName": "ADMIN",
            "avatar": "https://www.speakingtigerbooks.com/wp-content/uploads/2017/05/default-avatar.png",
            "message": "tesasdt"
        }
    ]
}
```


```json
{
    "returnCode": 1,
    "returnMessage": "Success",
    "data": {
        "conversationID": 4,
        "messages": [
            {
                "messageID": 13,
                "conversationID": 4,
                "sender": 2,
                "message": "tesasdt",
                "timestamp": "2019-12-20 19:37:46"
            },
            {
                "messageID": 14,
                "conversationID": 4,
                "sender": 1,
                "message": "as asdsad",
                "timestamp": "2019-12-20 19:37:54"
            },
            {
                "messageID": 15,
                "conversationID": 4,
                "sender": 1,
                "message": "as asdsasad sada",
                "timestamp": "2019-12-20 19:38:08"
            },
            {
                "messageID": 16,
                "conversationID": 4,
                "sender": 2,
                "message": "as asaaaaaaaaaaaaaaa sada",
                "timestamp": "2019-12-20 19:38:14"
            }
        ]
    }
}
```