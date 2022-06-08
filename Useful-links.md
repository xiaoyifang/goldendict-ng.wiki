# Links

## Official wiki
[official wiki](https://github.com/goldendict/goldendict/wiki)

## How to compile qt from source
Official qt release does not support mp4. For someone who have the need to support video .
```
 configure -opensource -confirm-license -verbose -platform win32-msvc2019 -release -mp -icu -qt-pcre -qt-zlib -openssl -opengl dynamic -qt-freetype -qt-harfbuzz -qt-libpng -qt-libjpeg -no-sql-mysql -qt-sqlite -qt-tiff -qt-webp -webengine-proprietary-codecs -nomake tests -nomake examples -prefix "E:\Qt\Qt5.15.2_custom\5.15.2\msvc2017_64" -skip qtdoc -skip qtquickcontrols -skip qtscript -skip qtxmlpatterns -I D:\tools\icu4c-69_1-Win64-MSVC2019\include -L D:\tools\icu4c-69_1-Win64-MSVC2019\lib64 -I D:\tools\OpenSSL-Win64\include -L D:\tools\OpenSSL-Win64\lib
```

[Qt official build qwebengineview](https://doc.qt.io/qt-5/qtwebengine-features.html#:~:text=Qt%20WebEngine%20supports%20the%20MPEG%2D4%20Part%2014%20(MP4)%20file%20format%20only%20if%20the%20required%20proprietary%20audio%20and%20video%20codecs%2C%20such%20as%20H.264%20and%20MPEG%20layer%2D3%20(MP3)%2C%20have%20been%20enabled.%20Proprietary%20codecs%20can%20be%20enabled%20by%20passing%20the%20following%20option%20to%20the%20configure%20tool%20when%20configuring%20Qt%3A)




[Build qt 5.15](http://wiki.digitser.cn/en-US/qt/compile5.15.html)

[Build qt on windows](https://tanjoe.github.io/2020/09/21/%E5%9C%A8Windows%E7%8E%AF%E5%A2%83%E4%B8%8B%E7%BC%96%E8%AF%91Qt-5-15-1/)

[VS2019 build error U1077](https://0cch.com/2021/02/03/msvc-build-qt5.15.2-error/)

[VS2019 patch](https://codereview.qt-project.org/c/qt/qtwebengine-chromium/+/321741)



# how to add tts to goldendict in linux
https://askubuntu.com/questions/458584/how-can-i-add-text-to-speech-to-goldendict


# description about wildcard
https://support.microsoft.com/en-us/office/examples-of-wildcard-characters-939e153f-bd30-47e4-a763-61897c87b3f4
