เราจะมาทดสอบดึงเลขสุ่มของ ramdom.org กันฮะ

แต่ก่อนจะดึงข้อมูล api ของเค้าได้ เราต้องมี api key ก่อนนะฮะ

วิธีการก็ไม่ยากครับ เข้าไปที่เว็บ [https://api.random.org/json-rpc/1/](https://api.random.org/json-rpc/1/) จากนั้นจะเห็นปุ่ม "Get a Beta Key" เมื่อกดเข้าไปก็ใส่อีเมลที่จะให้เขาส่ง api key มาให้เราได้เลยฮะ

หลังจากได้ api key แล้ว เราก็มาทดสอบยิง request กันหน่อยดีกว่า
โจทย์คือ **"อยากได้ตัวเลขที่สุ่มระหว่าง 1000-9999"**

### สิ่งที่ผมเตรียมจะยิง request มีดังนี้
* Url = https://api.random.org/json-rpc/1/invoke
* Header = Content-Type: application/json-rpc
* Method = POST
* Body = 
```json
{
    "jsonrpc": "2.0",
    "method": "generateIntegers",
    "params": {
        "apiKey": "api key เอามาใส่ตรงนี้ได้เลยครับ",
        "n": 1,
        "min": 1000,
        "max": 9999,
        "replacement": true
    },
    "id": 42
}
```

### หลังจากลองทดสอบยิงดู จะได้ผลลัพท์ประมาณนี้

```json
{
    "jsonrpc": "2.0",
    "result": {
        "random": {
            "data": [
                1266
            ],
            "completionTime": "2017-03-29 03:35:00Z"
        },
        "bitsUsed": 13,
        "bitsLeft": 249984,
        "requestsLeft": 998,
        "advisoryDelay": 40
    },
    "id": 42
}
```

**เลขสุ่มที่เป็นผลลัพท์เอาจาก result->random->data**

เรียบร้อยครับสำหรับบทความนี้ ขอบคุณครับ

### [บทความถัดไป -> เชื่อมต่อ ramdom api กับ Android](https://github.com/weeravit/GuessNumber/wiki/%E0%B9%80%E0%B8%8A%E0%B8%B7%E0%B9%88%E0%B8%AD%E0%B8%A1%E0%B8%95%E0%B9%88%E0%B8%AD-ramdom-api-%E0%B8%81%E0%B8%B1%E0%B8%9A-Android)