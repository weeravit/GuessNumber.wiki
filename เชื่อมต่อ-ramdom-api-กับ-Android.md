สำหรับการเชื่อมต่อใน Android นั้น ผมใช้ [Retrofit](https://square.github.io/retrofit/) ถ้าใครเขียน Android คงจะรู้จักตัวนี้ดีอยู่แล้ว ในบทความนี้ผมอาจจะพูดถึงวิธีการคร่าวๆ คงไม่ได้ลงลึกเรื่อง Code สักเท่าไหร่

อันดับแรก ก่อนเราจะทำอะไรกับ internet เราก็ต้องขอ permission ก่อนเลยครับ
ส่วน lib ที่เลือกใช้ก็ [Retrofit](https://square.github.io/retrofit/) กับ Gson Converter

จากนั้นผมก็นำ request spec ที่เตรียมไว้มาแปลงเป็น code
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

### To ...

```java
@POST("invoke")
@Headers("Content-Type: application/json-rpc")
Call<RandomResponse> getRandomNumber(@Body RandomRequest randomRequest);
```

พวก api key หรือ constant ต่างๆผม ได้ยัดส่งไปใน RandomRequest Model เมื่อมีการเรียก getRandomNumber() หน้าตาตัวอย่างเป็นแบบนี้
```java
public static RandomRequest create() {
        Params params = new Params();
        params.setApiKey(Constants.API_KEY);
        params.setMin(1000);
        params.setMax(9999);
        params.setN(1);
        params.setReplacement(true);

        RandomRequest request = new RandomRequest();
        request.setId(42);
        request.setJsonrpc("2.0");
        request.setMethod("generateIntegers");
        request.setParams(params);

        return request;
}
```

### Tip!: เราไม่ต้องเอารูปแบบ json มาพิมพ์เองให้เป็น Model ทั้งหมดก็ได้นะครับ ผมเลือกใช้ [http://www.jsonschema2pojo.org/](http://www.jsonschema2pojo.org/) เป็นตัวแปลง json -> java class ชีวิตสะบายขึ้นเยอะะะ

หลังจาก setup retrofit อะไรตรงนี้เสร็จแล้ว ผมก็ได้ลองไปทดสอบเรียก api เพื่อ log ดูว่าได้ค่ามาไหม
```java
HttpManager.getInstance()
           .getRandomNumber()
           .enqueue(new Callback<RandomResponse>() {
              @Override
              public void onResponse(Call<RandomResponse> call, Response<RandomResponse> response) {
                  int randomNumber = response.body().getResult().getRandom().getData().get(0);
                  Log.d("MyApp", "onResponse: " + randomNumber);
              }

              @Override
              public void onFailure(Call<RandomResponse> call, Throwable t) {
              }
          });
```

ถ้าได้ตัวเลขออกมาทาง log ก็แสดงว่าเชื่อมต่อสำเร็จแล้วฮะ จบแล้วครับบทความนี้ ขอบคุณครับ

### [บทความถัดไป -> เขียน logic การเดาตัวเลขที่ได้จากการสุ่มของ api](https://github.com/weeravit/GuessNumber/wiki/%E0%B9%80%E0%B8%82%E0%B8%B5%E0%B8%A2%E0%B8%99-logic-%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B9%80%E0%B8%94%E0%B8%B2%E0%B8%95%E0%B8%B1%E0%B8%A7%E0%B9%80%E0%B8%A5%E0%B8%82%E0%B8%97%E0%B8%B5%E0%B9%88%E0%B9%84%E0%B8%94%E0%B9%89%E0%B8%88%E0%B8%B2%E0%B8%81%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%AA%E0%B8%B8%E0%B9%88%E0%B8%A1%E0%B8%82%E0%B8%AD%E0%B8%87-api)