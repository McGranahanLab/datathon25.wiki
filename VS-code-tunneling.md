* Navigate to your directory and create a subdirectory for the VS code:
```
cd /SAN/colcc/datathon25/teams/team0
mkdir VS_code && cd VS_code
```

* Download the software code

`curl -Lk 'https://code.visualstudio.com/sha/download?build=stable&os=cli-alpine-x64' --output vscode_cli.tar.gz`

untar the downloaded archive:

`tar -xf vscode_cli.tar.gz`


* Start an interactive session

`qrsh -l tmem=10G,h_vmem=10G,h_rt=01:00:00`

* Navigate to the directory with VS code

`cd /SAN/colcc/datathon25/teams/team0/VS_code`

* Create a secure tunnel

`./code tunnel `


to avoid prompt:

`./code tunnel --accept-server-license-terms`

if you need debug:

`./code tunnel --log debug --accept-server-license-terms --verbose`

if you installed in non-home directory:

`./software/code tunnel --log debug --accept-server-license-terms --verbose`


* Follow the instructions showing up to set up the server. Once connected you can us VS code in you web browser.

* If you would like to use VS Code application, you would need to use remote-tunnel extension, see here: https://code.visualstudio.com/docs/remote/tunnels#_remote-tunnels-extension

Useful link: https://code.visualstudio.com/docs/remote/tunnels
