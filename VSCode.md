# VSCode関連の覚書き

## ■settings.json


**推奨設定まとめ**

``` json
{
    // ミニマップを表示するかどうかを制御します
    "editor.minimap.enabled": false,
    // 有効な場合、ファイルを開くときに文字セット エンコードを推測します
    "files.autoGuessEncoding": true,
    
    // Whether to lint Python files using flake8
    "python.linting.flake8Enabled": true
}
```

---
## ■拡張機能

- [Git History (git log)](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)  
  以下でGitのコミットログを視覚的に見れる。  
  Ctrl + shift + p ⇒ Git: View History (git log)

- [Git Lens — git blame annotations, code lens, and more](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)  
  まだ試してないけど、良いらしい。

- [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)  
  ショートカットやフォーマッター（右クリックメニューにある）があって良さそう。

---

- Excel Viewer
- Git History
- Git Lens
- Japanesse Language Pack for Visual Studio Code
- Markdown All in One
- Markdown PDF
- Python
- Rainbow CSV
- robot framework language
- robotframework
- XML Tools
- YANG syntax highlighter
- Yang VS Code Extension
- vscode-pandoc
- Plant UML
- Markdown Preview Enhanced





---
## ■JavaScript

Node.jsを入れればデバックできる。

  -  Node.js→これは普通にWinにインストール
  -  CodeRunner→これは拡張機能

- jsconfig.json  
 ```
  {
    "compilerOptions": {
        "target": "es6",
        "module": "commonjs"
    }
  }
 ```
