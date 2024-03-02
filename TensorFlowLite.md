# Инструменты разработки для Android

TensorFlow Lite предоставляет ряд инструментов для интеграции моделей в приложения для Android. Опишем инструменты разработки для использования при создании приложений на C++. Библиотеки C и C++ для TensorFlow Lite в первую очередь предназначены для разработчиков, использующих Android Native Development Kit (NDK) для создания своих приложений. Есть два способа использовать TFLite через C++, если вы создаете свое приложение с помощью NDK: 
1. **TFLite C API**
2. **TFLite C++ API** 

Мы будем использовать **TFLite C++ API** для удобства, поскольку обучение модели и взаимодействие с `BOINC API` происходит на языке C++. 

Для того, чтобы использовать **TFLite C++ API** в своем вычислительном приложении, необходимо собрать динамическую библиотеку из `source` кода TensorFlow.

В первую очередь нам понадобится клонировать репозиторий:
```
git clone https://github.com/tensorflow/tensorflow.git
```

Поскольку на этапе сборки библиотеки именно под Android встречается масса различных проблем, мы будем использовать наиболее стабильную и в тоже время актуальную версию `tensorflow-r2.14`.
```
cd tensorflow 
git checkout -b r2.14
```

Дальше необходимо установить систему сборки [Bazel](https://docs.bazel.build/versions/4.0.0/install.html) версии `6.1.0`.

# Процесс сборки библиотеки

Перед запуском команды `bazel build` вам необходимо настроить процесс сборки. Сделайте это, выполнив
```
./configure
```

Файл `configure` находится в корне каталога tensorflow, в котором мы уже находимся.
Теперь нам нужно ввести некоторые конфигурации в командной строке:

```
$ ./configure
You have bazel 6.1.0 installed.
Please specify the location of python. [Default is /opt/homebrew/opt/python@3.11/bin/python3.11]: /usr/bin/python3
```

Во-первых, это местоположение python, потому что `./configure` выполняет файл `.configure.py`.
Выберите местоположение, в котором установлен `python3`, в противном случае последующая сборка завершится неудачей.

Дальше, 

```
Found possible Python library paths:
  /Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/site-packages
  /Library/Python/3.9/site-packages
Please input the desired Python library path to use.  Default is [/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/site-packages]
```
Нажмите `Enter`, чтобы использовать стандартные пакеты сайта, которые содержат необходимые библиотеки для сборки TF.

Дальше,
```
Do you wish to build TensorFlow with ROCm support? [y/N]: N
No ROCm support will be enabled for TensorFlow.

Do you wish to build TensorFlow with CUDA support? [y/N]: N
No CUDA support will be enabled for TensorFlow.

Do you wish to download a fresh release of clang? (Experimental) [y/N]: N
Clang will not be downloaded.

Please specify optimization flags to use during compilation when bazel option "--config=opt" is specified [Default is -Wno-sign-compare]: 
```
Введите, как показано выше, в последней строке введите `Enter`.
Затем он спросит вас, следует ли настраивать ./WORKSPACE для сборок Android, введите **y**, чтобы добавить конфигурации.

```
Would you like to interactively configure ./WORKSPACE for Android builds? [y/N]: y
Searching for NDK and SDK installations.

Please specify the home path of the Android NDK to use. [Default is /Users/andrey/library/Android/Sdk/ndk-bundle]: /Users/andrey/Library/Android/sdk/ndk/21


Please specify the (min) Android NDK API level to use. [Available levels: ['16', '17', '18', '19', '21', '22', '23', '24', '26', '27', '28', '29', '30']] [Default is 26]: 


Please specify the home path of the Android SDK to use. [Default is /Users/andrey/library/Android/Sdk]: /Users/andrey/Library/Android/sdk/      


Please specify the Android SDK API level to use. [Available levels: ['30', '33', '34']] [Default is 34]: 


Please specify an Android build tools version to use. [Available versions: ['30.0.2', '33.0.1', '34.0.0']] [Default is 34.0.0]: 


Do you wish to build TensorFlow with iOS support? [y/N]: N
No iOS support will be enabled for TensorFlow.

Preconfigured Bazel build configs. You can use any of the below by adding "--config=<>" to your build command. See .bazelrc for more details.
	--config=mkl         	# Build with MKL support.
	--config=mkl_aarch64 	# Build with oneDNN and Compute Library for the Arm Architecture (ACL).
	--config=monolithic  	# Config for mostly static monolithic build.
	--config=numa        	# Build with NUMA support.
	--config=dynamic_kernels	# (Experimental) Build kernels into separate shared objects.
	--config=v1          	# Build with TensorFlow 1 API instead of TF 2 API.
Preconfigured Bazel build configs to DISABLE default on features:
	--config=nogcp       	# Disable GCP support.
	--config=nonccl      	# Disable NVIDIA NCCL support.
Configuration finished
```

Введите, как показано выше, в последней строке введите `Enter`. После чего конфигурация настроена и можно билдить саму библиотеку.

Чтобы сбилдить библиотеку, выполните команду:
```
bazel build -c opt --config=android_arm64 //tensorflow/lite:libtensorflowlite.so
```

Если все прошло успешно, файл библиотеки будет расположен по пути:
```
bazel-bin/tensorflow/lite/libtensorflowlite.so
```
