	markdown<br><div dir="rtl" align="right"><br># تثبيت ADB على ويندوز و لينكس 🛠<br><br>## على ويندوز 🪟<br>1. حمِّل **SDK Platform Tools** من موقع Google.<br>2. فكّ الضغط في مجلّد ثابت مثل `C:\adb\`.<br>3. أضف المجلّد إلى **PATH**:<br>&nbsp;&nbsp;`System Properties → Environment Variables → Path → New → C:\adb\`<br>4. افتح موجه الأوامر واكتب:<br>cmd
adb --version
<br>يجب أن يظهر رقم الإصدار.<br><br>## على لينكس / ماك 🐧🍎<br>bash
sudo apt install android-tools-adb # ديبيان/أوبونتو
brew install android-platform-tools # ماك (Homebrew)
adb version
<br><br>> مزيد من التفاصيل: [مقال تصحيح أخطاء USB على إدراك](https://idraaak.com/تصحيح-أخطاء-usb/)<br></div>