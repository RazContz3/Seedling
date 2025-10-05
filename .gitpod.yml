image:
  file: .gitpod.Dockerfile

tasks:
  - init: |
      haxe --version || true
      haxelib install lime
      haxelib install openfl
      haxelib install flixel
      haxelib run flixel-tools setup
      npm install -g http-server
    command: |
      lime build html5
ports:
  - port: 3000
    onOpen: open-preview
vscode:
  extensions:
    - mholo65.haxe
