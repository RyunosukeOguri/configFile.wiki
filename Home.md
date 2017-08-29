# GET STARTED

#### インストール

```
$ brew tap Homebrew/bundle
$ brew bundle
```

#### bundle できない場合

```
$ brew update --force
$ brew doctor
$ brew bundle
```

#### Mainリポジトリクローン
```
$ git clone git@github.com:RyunosukeOguri/configFile.git
```

#### Wikiリポジトリクローン
```
$ git clone https://github.com/RyunosukeOguri/configFile.wiki.git
```


# brew

#### search
```
$ brew search tig
```

#### install

単発インストール
```
$ brew install tig
```

Brewfileの項目を一括インストール
```
$ cd myconfig/configFile
$ brew bundle
```

#### create
```
$ brew brewdle dump
```

#### clean
```
$ brew brewdle cleanup
```

# brew cask

#### search
```
$ brew cask search 'awscli'
```

#### list
```
$ brew cask list
```