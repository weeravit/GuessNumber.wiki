แนวคิดสำหรับการเดาเลขสุ่มตัวนี้ไม่มีอะไรซับซ้อนมากครับ สิ่งที่ผมทำมีดังนี้

1. เมื่อเปิดแอพขึ้นมาให้ไปเรียก random api เพื่อนำเลขสุ่มที่ได้มาเก็บไว้ก่อน
2. ผู้ใช้งาน input ตัวเลขที่เดาเข้าไป แล้วนำเลขมาเปรียบเทียบดังนี้
```java
public String getMessageResult(int guessNumber) {
        if (guessNumber > getResultNumber()) {
            return "Your guess is " + guessNumber + " greater than result!";
        } else if (guessNumber < getResultNumber()) {
            return "Your guess is " + guessNumber + " less than result!";
        } else {
            return "Winner!";
        }
}
```
3. ถ้าผู้ใช้งานเดาถูก ผมจะสั่งให้ไป request ขอเลขสุ่มใหม่จาก random api, แต่ถ้าเดาไม่ถูกก็เดาได้เรื่อยๆจนกว่าจะถูกต้องครับ

จบแล้วครับสำหรับ logic การคิดของแอพนี้ ขอบคุณครับ