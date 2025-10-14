> Pada Versi 52, kamu bisa menambahkan Wallpaper sendiri, untuk standar hanya butuh file `bg.jpg` disimpan di internal memory `/sdcard/bg.jpg`

> Pada Versi 53, Tiap tema dapat dibuat wallpaper sendiri, jika tema bernama **Analog** maka harus dibuat dengan nama `/sdcard/Analog.jpg`, jika nama temanya **Analog Hytera** maka harus dibuat dengan nama `/sdcard/Analog Hytera.jpg`

Cara membuat Wallpaper agar sesuai dengan layar, dengan capture screen layarnya

<img width="320" height="240" alt="Capture" src="https://github.com/user-attachments/assets/521f8a5e-e09e-4b7c-b11c-85e37981dece" />

Lalu crop wilayah Garuda

<img width="320" height="124" alt="Crop" src="https://github.com/user-attachments/assets/cf26ab92-b305-4cff-9cc5-9a429ad2c69b" />

Dapatlah resolusi yang tepat, bisa kamu perbesar dengan proporsional atau biarkan seperti itu, lalu ganti gambarnya dengan yang kamu inginkan

<img width="320" height="124" alt="hasil" src="https://github.com/user-attachments/assets/9511c464-0495-47d1-a802-93c7b587350c" />

lalu simpan di perangkat dengan nama `/sdcard/bg.jpg` atau sesuai nama tema `/sdcard/Analog.jpg`

## Perintah capture screen
Adb
```bash
adb exec-out screencap -p > screenshot.png
```
scrcpy
```bash
scrcpy --capture screenshot.png
```

Atau gunakan aplikasi seperti bugjaeger atau adbappcontrol 