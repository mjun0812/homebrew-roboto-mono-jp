# mjun0812/homebrew-roboto-mono-jp (移転しました)

[RobotoMonoJP](https://github.com/mjun0812/RobotoMonoJP) 合成フォントの cask は、共通の tap [mjun0812/homebrew-tap](https://github.com/mjun0812/homebrew-tap) に移りました。このリポジトリに cask はなく、すでに入れた人への案内だけを残しています。

## 新しく入れる

```bash
brew install --cask mjun0812/tap/font-roboto-mono-jp
```

## この tap から入れた人

次の3つのコマンドで、新しい tap に移ります。

```bash
brew uninstall --cask font-roboto-mono-jp
brew untap mjun0812/roboto-mono-jp
brew install --cask mjun0812/tap/font-roboto-mono-jp
```

先に cask を外すのは、古い tap と新しい tap の両方を取り込んだときに、同じ名前の cask が2つになって `font-roboto-mono-jp` の指す先が決まらなくなるのを避けるためです。

## その他の入手方法

- 個別 family の ttf / otf を GitHub Releases から直接ダウンロード: <https://github.com/mjun0812/RobotoMonoJP/releases>
- ソースから生成: <https://github.com/mjun0812/RobotoMonoJP>

## License

配布物のフォントは [RobotoMonoJP のライセンス](https://github.com/mjun0812/RobotoMonoJP) (SIL Open Font License 1.1) に従います。
