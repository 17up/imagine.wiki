### SpineJs [Start](http://spinejs.com/docs/started)

> Uninstall NodeJs

` sudo rm -rf /usr/local/{bin/{node,npm},lib/node_modules/npm,lib/node,share/man/*/node.*} `

> Upgrade NodeJs

```
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
```

> Sublime 2 Plugin

```
cd ~/Library/Application\ Support/Sublime\ Text\ 2/Packages
git clone git://github.com/jashkenas/coffee-script-tmbundle CoffeeScript
git clone https://github.com/miksago/jade-tmbundle.git Jade
git clone https://github.com/LearnBoost/stylus.git Stylus
```

> Model fetch

```
Member.fetch
error: (e) ->
console.log e.status
```

### Jade [Command](http://jade-lang.com/command-line/)

[mixin](http://tjholowaychuk.com/post/7590787973/jade-mixins-includes)

`jade src/index.jade -o public`

### Hem

`hem server -d`

compress css
`npm install clean-css -g`

`cleancss -o style.min.css style.css`

### Coffeescript

`'b' of {a:1,b:2}`

### Stylus

不同高度的图片垂直居中 [vertical](http://www.student.oulu.fi/~laurirai/www/css/middle/)
```
div {position:relative;}
img {position:absolute;top:0;bottom:0;margin:auto;}
.image {min-height:50px}
```

mobile safari tap highlight
`-webkit-tap-highlight-color rgba(0,0,0,0)`