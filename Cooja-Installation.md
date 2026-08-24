# MacOS:

1. Make sure you have Xcode Command Line Utilities installed:
```
xcode-select --install
```

2. Install Homebrew:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

3. Get Java SDK using Homebrew:
```
brew install openjdk@21
```

4. Clone Contiki-NG
```
cd ~ && git clone https://github.com/contiki-ng/contiki-ng.git
cd contiki-ng
git submodule update --init --recursive
```

5. Start Cooja
```
cd tools/cooja
./gradlew run
```


# Linux

1. Install dependencies
```
sudo apt update
sudo apt install build-essential git
```

2. Java SDK
```
sudo apt install default-jdk ant
update-alternatives --config java
```

3. Clone Contiki-NG
```
git clone https://github.com/contiki-ng/contiki-ng.git
cd contiki-ng
git submodule update --init --recursive
```

4. Start Cooja
```
cd tools/cooja
./gradlew run
```

# Windows
Use WSL and follow instructions for Linux.