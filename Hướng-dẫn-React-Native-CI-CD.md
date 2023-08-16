**Xin chào mọi người đã đến trang hướng dẫn CICD của Nguyên và Tâm là 2 thành viên cộp cán của công ty 96, ngày hôm nay Nguyên và Tâm sẽ hướng dẫn làm thế nào để có thể config CI/CD một cách dễ hiểu nhất đến mọi người.**

**Nói sơ về lý thuyết một xíu, cái này các bạn có thể tự search trên mạng để đọc hoặc có thể hỏi con ChatGPT nha chứ ai gảnh ghi dài.**

## **Định nghĩa:**
> 1. - **CI(Continuous integration):** Hiểu đơn giản thì là quá trình đưa code lên review xem ok không ngon lành không(quá trình này diễn ra tự động các bạn có thể tìm SonarQue), xong install thư viện các kiểu rồi sau đó build ra file IPA và aab.
> 1. - **CD (Continuous deploy):** Đơn giản là sẽ cầm 2 cái file ipa và aab đưa lên testflight và firebase để sau đó bên tester và BA có thể manual test đó.
Nhìn chung là vậy còn ai hiểu thêm có thể search thêm hoặc nhìn cái hình này rồi tự nghiên cứu thêm
![ci_cd_image](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/ci_cd_workflow.jpg?raw=true)

## **Bước 1: Tạo Project** 
Đầu tiên chúng ta cần init một cái project mới nhé ở đây Nguyên sẽ clone project training-cicd-react-native, mọi người có thể clone project này về để xem nhưng cách tốt nhất để học vẫn là tạo một project mới nhé.
- Link repo: https://github.com/KhaiHoanTeam/training-cicd-react-native
- Ok sau khi clone thì mình đã có 1 project mới hoàn toàn.
![new_project](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/img_1.png?raw=true)
## **Bước 2: Tạo Bundle ID cho Project**
Sau khi đã có project bây giờ chúng ta hãy cũng bắt đầu setup CI/CD nào
- Trước đó chúng ta cần tạo 1 cái bundleId cho IOS, mình sẽ chỉ siêu chi tiết ở đây luôn hoặc nếu bạn đã biết thì có thể next qua bước này.
A. Tạo Bundle ID cho IOS: (làm theo các bước trong hình)

![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/create_bundleid_ios/create_bundle_id_1.png?raw=true)
Hình 1.1: https://developer.apple.com/account
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/create_bundleid_ios/create_bundle_id_2.png?raw=true)
Hình 1.2: Chọn App ID và continue
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/create_bundleid_ios/create_bundle_id_3.png)
Hình 1.3: Đặt Bundle ID cho project, ở đây mình đặt com.trainingcicd (các bạn cần để ý kĩ khúc này sau này sẽ liên quan tơi tạo môi trường), và quy tắc đặt tên thường sẽ là tên miền viết ngược lại. Ví dụ: google.com sẽ đặt com.google
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/create_bundleid_ios/create_bundle_id_5.png?raw=true)
Hình 1.4: Sau khi tạo xong thì các bạn mở xcode lên và điền vào cái bundle id mà bạn đã tạo và build deploy thử, nếu được thì là ok rồi đó. Còn deploy như thế nào thì google đi cái gì cũng đòi viết ra
B. Add firebase cho dự án: (làm theo các bước trong hình)
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/create_firebase_android/android_1.png?raw=true)
Hình 2.1: Vào đây https://console.firebase.google.com/ tạo 1 project mới nào
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/create_firebase_android/android_1.png?raw=true)
Hình 2.2: Add firebase vào project
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/create_firebase_android/android_1.png?raw=true)
Hình 2.3: Tải google-service.json về rồi cứ next next nha
Ok vậy là hoàn thành bước 2 rồi chúng ta tiếp nào
## **Bước 3: Cài đặt Fastlane. Fastlane là gì???**
Có vài cách để cài fastlane:https://docs.fastlane.tools/getting-started/ios/setup/ Nhưng ở đây mình sẽ chỉ các bạn cài bằng bundler
- Nói đơn giản để có thể tự động việc build và deploy ứng dụng của bạn thì đó chính là nhờ **Fastlane**
- Đầu tiên chúng ta cần chạy câu lệnh ``` bundle install --path vendor/bundle ``` để cài bundler để ta có thể cài fastlane
- Sau khi đã cài xong chúng ta thêm dòng này vào file Gemfile ```gem 'fastlane'```
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/gemfile_config.png?raw=true)
Hình 3.1: Thêm dòng này vào Gemfile
Sau đó ta nhập câu lệnh này để install: ```bundle install```
Rồi sau đó chúng ta chạy câu lệnh này để tra xem fastlane đã cài được chưa: ```bundle exec fastlane -v```
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/checkversion_fastlane.png?raw=true)
Hình 3.2: Ra được như vầy thì là ok rồi đó mọi người
## **Bước 4: Config fastlane** 
- Đầu tiên chúng ta sẽ tạo một thư mục ngoài cùng có tên

- Đầu tiên chúng ta sẽ tạo file CI để trigger build, các bạn có thể vào đây và làm theo hướng dẫn chi tiết theo đường link này: https://docs.github.com/en/actions/quickstart. Nhưng ở đây Nguyên sẽ viết chi tiết và giải thích từng đoạn để mọi người có thể dễ hiểu để có thể áp dụng vào các project của Liberty Technology x KHH hoặc cho công ty 96.