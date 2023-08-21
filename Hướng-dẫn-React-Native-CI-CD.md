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
- Tạo thư mục fastlane-> tạo 1 file và đặt tên Fastfile rồi bắt đầu code thôi nào
Đây mình sẽ để config của dự án liberty exchange và sẽ giải thích từng dòng cho mọi người hiểu
```ts
before_all do // các đoạn code trong cái before_all này có nghĩa là nó sẽ thực hiện trước hết tất cả, ở đây là mình đang khai báo các ENV
  # env firebase
  ENV["FIREBASE_GROUP_TESTER"] = "liberty-exchange" //cái này các bạn vào firebase -> Release and Monitor -> App Distribution -> tạo 1 group tester thì cái này chính là cái bạn tạo đó, xong các bạn có thể add tester nào bạn muốn cho test :)
  # env ios
  ENV["INFO_PLIST_PATH"] = "ios/RNPracticeCiCd/Info.plist" // cái này thì cứ vào project của bạn theo cái đường dẫn đấy lấy cái tên project để thay vào thôi ở đây mình là Practice
  ENV["XCODEWORKSPACE_PATH"] = "./ios/RNPracticeCiCd.xcworkspace" // mấy dòng này tương tự trên
  ENV["IPA_PATH"]= "./build/ios/ipa/RNPracticeCiCd.ipa"
  ENV["XCODEPROJ_PATH"] = "ios/RNPracticeCiCd.xcodeproj"
  ENV["TEAM_ID"] = "125636177" // cái này mình cũng ko biết là lấy ở chỗ nào, nhưng theo anh Ngọc thì bạn cứ điền bừa rồi nó sẽ báo sai rồi trả về 1 list cho bạn chọn. Mình có tìm hiểu thì đúng là ghi bừa ra, và cái này gọi là Developer Portal Team ID -> vào đây để đọc thêm https://docs.fastlane.tools/actions/team_id/
  ENV["RCT_NO_LAUNCH_PACKAGER"] = "1"
  ENV["IOS_APP_SCHEME"]="RNPracticeCiCd"
  # env android
  ENV["AAB_PATH"] = './android/app/build/outputs/bundle/release/app-release.aab' // còn đây là android cứ để yên cũng được
  ENV["APK_PATH"] = "./android/app/build/outputs/apk/release/app-universal-release.apk"
  ENV["GRADLE_FILE_PATH"] = "./android/app/build.gradle"
end

"################### IOS ###################"
platform :ios do

  change_log = changelog_from_git_commits( //https://docs.fastlane.tools/actions/changelog_from_git_commits/ các bạn có thể đọc thêm ở đây
    commits_count: 1,
    pretty: "%cd - %s",
    match_lightweight_tag: false,
  )

  desc "Increase build number"
  lane :increase_build_number_ios do
    previous_build_number = latest_testflight_build_number(
      username: ENV["FASTLANE_USER"], // những cái này chúng ta sẽ config ở trên github trong settings của repo mình sẽ để hình ảnh chi tiết phía dưới giúp bạn hiểu rõ ràng // FASTLANE_USER chính là user login apple của bạn
      team_id: ENV["TEAM_ID"], // cái này là Developer Portal Team ID mình có config ở trên
      app_identifier: ENV["IOS_APP_IDENTIFIER"], // cái này thì là cái bundle ID á
    )

    increment_build_number(
      build_number: previous_build_number + 1, // này thì tăng build number sau mỗi lần build 
      xcodeproj: ENV["XCODEPROJ_PATH"]
    )
  end

  desc "Build ipa file" //sau cái đống phía trên mình sẽ tới bước build ipa 
  lane :build_ios do |options|
    set_info_plist_value(
      path: ENV["INFO_PLIST_PATH"], // cái này đã config ở trong before do all nè 
      key: "CFBundleDisplayName", value:ENV["APP_NAME"] // app name
    )

    configuration= 'ReleaseStaging' // ở đây sẽ là bước xem mình đã chọn môi trường nào, tí mình sẽ có 1 một bước nói rõ về cách config môi trường nhé
    if options[:mode] === 'pro'
      puts '------------------------------'
      puts '----BUILD IOS MODE App Store-----'
      configuration = 'ReleaseProd'
    end

    build_app( //những cái dưới này thì cứ để yên vầy thôi.
      configuration: configuration,
      scheme: ENV["IOS_APP_SCHEME"],
      export_method: 'app-store',
      workspace: ENV["XCODEWORKSPACE_PATH"],
      output_directory: "./build/ios/ipa/",
      clean: true,
      silent: true,
      xcargs: "-allowProvisioningUpdates",
      export_options: {
        provisioningProfiles: {
          ENV["IOS_APP_IDENTIFIER"] => ENV["IOS_STORE_PROVISION"]
        }
      }
    )
  end

  desc "Build app-store"
  lane :build_appstore do |options|
    increase_build_number_ios()
    build_ios(mode: options[:mode])
  end

  desc "Upload to testflight IOS" //sau khi có file ipa thì bước này nó sẽ đưa lên testflight
  lane :upload_test_flight do
    upload_to_testflight(
      changelog: change_log,
      app_identifier: ENV["IOS_APP_IDENTIFIER"],
      username: ENV["FASTLANE_USER"],
      team_id: ENV["TEAM_ID"],
      ipa: ENV["IPA_PATH"],
      distribute_external: true,
      groups: ["liberty-external"],
      reject_build_waiting_for_review: true,
      notify_external_testers: true,
      skip_waiting_for_build_processing: false,
    )
  end
end

"################### ANDROID ###################"
platform :android do
  desc "Build android apk file"
  lane :build_apk do // cái này nhìn chung cũng dễ hiểu, để build được file apk thì trước đó ta clean, sau đó là build file apk type release
    # gradle(task: 'clean', project_dir: 'android')
    gradle(task: 'assemble', build_type: 'Release', project_dir: './android')
  end

  desc "Build android aab file"
  lane :build_aab do // tương tự trên nhưng này là build file aab
    gradle(task: 'clean', project_dir: 'android') 
    gradle(task: 'bundle', build_type: 'Release', project_dir: './android')
  end

  desc "Release APK to firebase" // như desc thì cái này đưa apk lên firebase, thường thì link apk này sẽ đưa cho mkt để dùng cho trường hợp các máy dùng huaweii
  lane :distribute_firebase_apk do
    change_log = changelog_from_git_commits(
      commits_count: 1,
      pretty: "%cd - %s",
      match_lightweight_tag: false,
    )

    firebase_app_distribution(
      app: ENV["ANDROID_FIREBASE_ID"],
      apk_path: ENV["APK_PATH"],
      groups: ENV["FIREBASE_GROUP_TESTER"],
      release_notes: change_log,
      firebase_cli_token: ENV["FIREBASE_CLI_TOKEN"] // cái token này nó có ý nghĩa như là để đăng nhập cái tài khoản firebase của bạn để upload file lên á 
    )
  end

  desc "Release AAB to firebase" // đưa file aab lên firebase
  lane :distribute_firebase_aab do
    change_log = changelog_from_git_commits(
      commits_count: 1,
      pretty: "%cd - %s",
      match_lightweight_tag: false,
    )

    firebase_app_distribution(
      app: "1:810091401152:android:5cbd100e8929876bd68225",
      apk_path: ENV["AAB_PATH"],
      groups: ENV["FIREBASE_GROUP_TESTER"],
      release_notes: change_log,
      firebase_cli_token: ENV["FIREBASE_CLI_TOKEN"],
      android_artifact_type: "AAB"
    )
  end
end
```

## **Bước 5: Config ENV** 

- Ở đây mình sẽ config Prod trước rồi tí ở dưới mình sẽ làm thêm môi trường staging và dev nha.

![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/setup%20env/setup_4.png?raw=true)
Hính 4.1: Chúng ta sẽ config các biến secret trước.

CONFIG_ENV_PROD_BASE64: cái này bạn chuyển sang base64 cái đoạn bên dưới rồi copy bỏ vào (nhớ chỉnh lại theo dự án

```
NODE_ENV=staging
ENV=STAGING

# App name
APP_NAME=[S]TrainingCICD

# API Url
API_URL=https://staging.libertycurrencyexchange.com.kh // các bạn thay api url theo dự án ở đây

# Android
ANDROID_APP_ID=com.trainingcicd
ANDROID_FIREBASE_ID="1:260465327983:android:079732a4b04ca845a1329a"
# IOS
IOS_APP_IDENTIFIER=com.trainingcicd
IOS_STORE_PROVISION=Store Liberty Exchange Stg
IOS_FIREBASE_ID= "1:260465327983:ios:c46be0c496216c4ba1329a"
IOS_APP_ID=6462659738
```

FASTLANE_APPLE_APPLICATION_SPECIFIC_PASSWORD: Cái này là bạn sẽ cung cấp 1 cái password xác định nếu bạn có bảo mật 2 lớp (https://docs.fastlane.tools/best-practices/continuous-integration/) vào đây đọc thêm
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/setup%20env/setup_1.png?raw=true)
Hình 4.2: ở đây mình có để 1 cái hình mẫu, bạn tạo xong rồi paste vào biến trên trong github.

FASTLANE_USER và FASTLANE_PASSWORD: 2 cái này thì là nick để bạn đăng nhập tài khoản developer apple

FIREBASE_CLI_TOKEN: cái này là cái token gen ra từ tài khoản firebase của bạn để fastlane có thể đăng nhập vào mà up file lên.
![](https://github.com/KhaiHoanTeam/training-cicd-react-native/blob/main/img/setup%20env/setup_2.png?raw=true)
Hình 4.3: https://firebase.google.com/docs/cli?hl=vi#sign-in-test-cli các bạn vào đây để xem đăng nhập firebase cli
PRO_GOOGLESERVICE_INFO_PLIST và PRO_GOOGLE_SERVICES_JSON: 2 cái này là 2 file mà khi tạo app trên firebase, các bạn copy rồi bỏ vào

RELEASE_KEYSTORE_BASE64: ```keytool -genkeypair -v -storetype PKCS12 -keystore my-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000``` nhập lệnh này để gen ra cái keystore. Sau khi có file prod.keystore bạn chạy lệnh này ```cat [tên_file].keystore | base64```

Viết script deploy.sh: Tạo file scripts/deploy.sh
```sh

# /bin/bash -l
source scripts/func/config.sh
export LANG=en_US.UTF-8

ENV_STG="stg"
ENV_PRO="pro"
PATH_BUILD_ACTION="scripts/func/build_action/build_action.sh"
PATH_CUSTOM_BUMP_ACTION="scripts/func/bump_action/bump_action.sh"

title="Select Build Environment:"
prompt="Select Option: "
options=("Staging" "Production" "Bump Version")

echo "$title"
PS3="$prompt "
select opt in "${options[@]}" "Thoat"; do
  case "$REPLY" in
  1) echo "Select Build $opt" && bash $PATH_BUILD_ACTION $ENV_STG && break ;; //bước này sẽ chạy script build action và chọn môi trường
  2) echo "Select Build $opt" && bash $PATH_BUILD_ACTION $ENV_PRO && break ;; // giống trên nhưng là prod
  3) echo "Select $opt" && bash $PATH_CUSTOM_BUMP_ACTION && break ;;
  $((${#options[@]} + 1)))
      echo "Goodbye!"
      exit 0
      ;;
  *)
      echo "Sai lua chon. chon lai."
      continue
      ;;
  esac
done

```
Viết script config.sh: Tạo file scripts/func/config.sh
```sh
#!/bin/sh
TAG_NAME=$1

check_format_tag() {
  if [[ "$TAG_NAME" =~ [a-z]{3}-([0-9]{1,3}(\.|\+)){3}[0-9]{1,3} ]]; then
      echo "INFO: Tag name $TAG_NAME is the right format tag name for building the new version."
  else
      echo "ERROR: Tag name $TAG_NAME is NOT the right format tag name for building the new version."
      exit 1
  fi
}

get_regex_version() {
  echo '[a-z]{3}|[0-9]{1,3}'
}

set_version_app() {
  perl -i -pe "s/^\s*versionCode\s*\d*$/'        versionCode ${2}'/e" android/app/build.gradle
  perl -i -pe "s/^\s*versionName\s*\"\d*.\d*.\d*\"$/'        versionName \"${1}\"'/e" android/app/build.gradle

  perl -i -pe "s/^\s*CURRENT_PROJECT_VERSION\s*=\s*\d*.\d*.\d*;$/'        CURRENT_PROJECT_VERSION = $2;'/e" ios/LibertyApp.xcodeproj/project.pbxproj
  perl -i -pe "s/^\s*MARKETING_VERSION\s*=\s*\d*.\d*.\d*;$/'        MARKETING_VERSION = $1;'/e" ios/LibertyApp.xcodeproj/project.pbxproj
}

split_version() {
  VERSION=($(grep -oE $(get_regex_version) <<<"$TAG_NAME")) //truyền vào tag_name để split từng con số trong version ra ví dụ stg-1.1.1+1
  VERSION_ENV=${VERSION[0]} //stg
  VERSION_MAJOR=${VERSION[1]} //1
  VERSION_MINOR=${VERSION[2]} //1
  VERSION_PATCHES=${VERSION[3]} //1
  VERSION_BUILD_NUMBER=${VERSION[4]} //+1
  VERSION_FULL=${VERSION_MAJOR}.${VERSION_MINOR}.${VERSION_PATCHES}
  if [$2 == "environment"]; then
    echo $VERSION_ENV
  else
    echo $VERSION_FULL
  fi

}



```


Viết script build_config.sh: Tạo file scripts/func/build_action/build_config.sh

```sh
source scripts/func/config.sh

fc_convert_tag() {
    local isBump="${2:-false}"
    VERSION_BUILD=($(grep -oE $(get_regex_version) <<<"${1}"))
    VERSION_ENV=${VERSION_BUILD[0]}
    VERSION_MAJOR=${VERSION_BUILD[1]}
    VERSION_MINOR=${VERSION_BUILD[2]}
    VERSION_PATCH=${VERSION_BUILD[3]}
    VERSION_NUMBER=${VERSION_BUILD[4]}
    if "$isBump" ; then
        VERSION_PATCH=$((VERSION_PATCH + 1))
        VERSION_NUMBER=$([ ${VERSION_ENV} == 'pro' ] && echo $((VERSION_NUMBER + 1)) || echo $((1)))
    else
        VERSION_NUMBER=$((VERSION_NUMBER + 1))
    fi
    echo "${VERSION_ENV}-${VERSION_MAJOR}.${VERSION_MINOR}.${VERSION_PATCH}+${VERSION_NUMBER}"
}

fc_prompt_option() {
    prompt="Select Build Option: "
    options=("SKIP VERSION (${1})" "BUMP VERSION (${2})")

    PS3="$prompt"
    select opt in "${options[@]}" "Thoat"; do
    case "$REPLY" in
    1) echo ${1} && break ;;
    2) echo ${2} && break ;;
    $((${#options[@]} + 1)))
        exit 1
        ;;
    *)
        echo "Sai lua chon. chon lai."
        continue
        ;;
    esac
    done
}

fc_prompt_confirm() {
  prompt="Confirm Build Tag: ${1} ? "
  options=("Confirm")

  PS3="$prompt"
  select opt in "${options[@]}" "Thoat"; do
      case "$REPLY" in
      1) echo "${1}" && break ;;
        $((${#options[@]} + 1)))
          exit 0
          ;;
        *)
        echo "Sai lua chon. chon lai."
        continue
        ;;
      esac
  done
}

```
Viết script deploy.sh: Tạo file scripts/func/build_action/build_action.sh

```sh
# /bin/bash -l
source scripts/func/config.sh
source scripts/func/build_action/build_config.sh
export LANG=en_US.UTF-8

ENV=$1
git fetch --tags -f
TAG_NAME=""
# FETCH TO GET PRO TAG
# PRO TAG VERSION
TAG_PRO="$(git tag -l --sort=-version:refname 'pro-*' | head -n 1)"
VERSION_PRO=($(grep -oE $(get_regex_version) <<<"$TAG_PRO"))
VERSION_PRO_PATCH=${VERSION_PRO[3]}

if [ $ENV != "pro" ]; then //check nếu env khác pro
    # FETCH TO GET CURRENT BUILD TAG
    # STG TAG VERSION
    TAG_BUILD="$(git tag -l --sort=-version:refname $ENV-* | head -n 1)"
    VERSION_BUILD=($(grep -oE $(get_regex_version) <<<"$TAG_BUILD"))
    VERSION_BUILD_PATCH=${VERSION_BUILD[3]}
    echo "CURRENT TAG: ${TAG_BUILD}"
    if [ $VERSION_PRO_PATCH = $VERSION_BUILD_PATCH ]; then
        echo "NEW PRO BUILD TAG FOUND: ${TAG_PRO}"
        SKIP=""$(fc_convert_tag $TAG_BUILD)
        BUMP=""$(fc_convert_tag $TAG_BUILD true)
        TAG_NAME=$(fc_prompt_option $SKIP $BUMP)
    else
        SKIP=$(fc_convert_tag $TAG_BUILD)
        TAG_NAME=$(fc_prompt_confirm $SKIP)
    fi
else
    echo "CURRENT TAG: ${TAG_PRO}"
    SKIP_PRO=$(fc_convert_tag $TAG_PRO)
    BUMP_PRO=$(fc_convert_tag $TAG_PRO true)
    TAG_NAME=$(fc_prompt_option $SKIP_PRO $BUMP_PRO)
fi

if [ ! -z "$TAG_NAME" -a "$TAG_NAME" != " " ]; then // nếu tag name ok thì chúng ta sẽ chạy script tag.sh
    echo "NEW TAG: ${TAG_NAME}"
    cd scripts && chmod +x tag.sh && ./tag.sh $TAG_NAME
fi


```
Viết script tag.sh: Tạo file scripts/func/tag.sh
```sh
# /bin/bash -l
source func/config.sh
export LANG=en_US.UTF-8

TAG_NAME=$1

check_format_tag $TAG_NAME

cd ..
// sau khi đánh tag xong mình sẽ push lên thì bước tiếp theo CI nó sẽ tự trigger
echo "New release for $TAG_NAME at $(date '+%d/%m/%Y %H:%M:%S')" >>release.txt
BRANCH=$(git branch | sed -n -e 's/^\* \(.*\)/\1/p')
HEAD_HASH="$(git rev-parse --short HEAD)" 
{
  git add release.txt &&
    git commit -m "EX-0/build: New release for $TAG_NAME at $(date '+%d/%m/%Y %H:%M:%S')" &&
    git push origin $BRANCH &&
    git tag -a $TAG_NAME -m "New release for $TAG_NAME" &&
    git push origin $TAG_NAME
} || {
  git reset --soft $HEAD_HASH
  git checkout $HEAD_HASH release.txt 
}


```


- Đầu tiên chúng ta sẽ tạo file CI để trigger build, các bạn có thể vào đây và làm theo hướng dẫn chi tiết theo đường link này: https://docs.github.com/en/actions/quickstart. Nhưng ở đây Nguyên sẽ viết chi tiết và giải thích từng đoạn để mọi người có thể dễ hiểu để có thể áp dụng vào các project của Liberty Technology x KHH hoặc cho công ty 96.