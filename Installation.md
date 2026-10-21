## Windows
[Download](https://github.com/codelao/Yield-Revealed/releases/latest) the official .exe installer from the latest release and follow the steps indicated there.

## Linux/macOS
Run:
```
wget https://github.com/codelao/Yield-Revealed/raw/main/setup/install.sh && bash install.sh
```
Or [download](https://github.com/codelao/Yield-Revealed/releases/latest) **install.sh** file from the latest release, then run it with:
```
bash install.sh
```
Both ways will install and setup Yield Revealed on the path specified in output (only if installation was successful).<br><br>
Finally, launch Yield Revealed by using the following command from the project's root folder:
```
node server.js
```

## Manual Installation
Clone the repo:
```
git clone https://github.com/codelao/Yield-Revealed.git
```
Launch Yield Revealed by using the following command from the project's root folder
```
node server.js
```
<br>Please note that if you prefer this method, you also need to manually install all dependencies. The easiest way to do so is to run the following command from the project's root folder:
```
python -m pip install -r requirements.txt && npm ci
```