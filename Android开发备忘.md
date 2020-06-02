###  目录
* [ADB](#ADB)
### ADB
*  打印当前运行的activity<br>
`adb shell dumpsys window|findstr mCurrent`<br>
`adb shell dumpsys window|grep mCurrent`

### How to add a Git Android library project as a sub-module
*  Step 1: Create Android project
*  Step 2: Add the project to version control system (VCS)
*  Step 3: From the bottom version control menu, add all the Unversioned Files to the VCS
*  Step 4: From android studio project terminal add git sub-module<br>
`git submodule add https://XXX@bitbucket.org/YYY/ZZZ.git`<br>
make sure the sub module save location folder name is different than the original library project name, else you might get conflicts.
*  Step 5: You will get a message like this<br>
click on add root
now you can see multiple git repositories at the right bottom of the android studio
### 证书转换
`openssl x509 -inform der -in old.cer -out  new.pem`

## 如何导出ANR
ANR目录文件导出方法

adb bugreport anrlog.zip

索关键字： "VM TRACES AT LAST ANR"