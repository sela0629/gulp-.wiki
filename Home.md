[TOC]
# 前言
我们现在项目中使用node + webpack + gulp。虽然平时会简单的使用，但是对里面具体的原理和框架结构并不是很了解，所以打算学习下gulp。

# 为什么使用gulp
Gulp基于Node.js的前端构建工具，通过Gulp的插件可以实现前端代码的编译（sass、less）、压缩、测试；图片的压缩；浏览器自动刷新，还有许多强大的插件可以在这里查找。比起Grunt不仅配置简单而且更容易阅读和维护，我们可以做一个对比：

# 安装
首先全局安装一遍
```JavaScript
cnpm install gulp -g
```
![](file:///C:/Users/sela/Documents/My%20Knowledge/temp/8b242434-ce8e-4092-b600-da24012c0b76/128/index_files/800db0db-5ea1-4f45-9a9a-81fb9cc62408.png)

 
项目本地安装下gulp，否则会报下面的错误。
```javascript
cnpm install --save-dev gulp
```
![](file:///C:/Users/sela/Documents/My%20Knowledge/temp/8b242434-ce8e-4092-b600-da24012c0b76/128/index_files/503d4288-6c5b-40da-b9dd-100ec450ae34.png)
 
# gulp Hello world!
创建一个项目文件夹（sela-first-gulp),并在该目录下执行cnpm init 命令：
```shell
cnpm init
```
npm init命令会为你创建一个package.json文件，这个文件保存着这个项目相关信息。比如你用到的各种依赖（这里主要是插件）（终端会自动出现下面内容，这里先随便填就行）。
创建完成后，执行下面命令：
```shell
cnpm install gulp --save-dev
```
这一次，我们局部安装Gulp。使用—save-dev，将通知计算机在package.json中添加gulp依赖。

 
执行完之后，gulp将创建node_modules文件夹，里面有个gulp文件夹。

在正式开始之前，我们再来明确下项目的目录结构。

# 目录结构
gulp非常之灵活，理解它的内部工作，你就能在项目中得心应手。
这篇文章我们使用通用的webapp目录结构：

在这个结构中，我们使用app文件夹作为开发目录（所有的源文件都放在这下面），dist文件夹用来存放生产环境下的内容。
这些文件名，你想怎么起都行，但请务必记住你的目录结构。现在我们来创建gulpfile.js。

# 第一个Gulp任务
（你需要先在根目录下创建一个gulpfile.js文件）

```javascript
var gulp = require('gulp');
```

这个命令告知Node去node_modules中查找gulp包，先局部查找，找不到就去全局环境查找。找到之后就会赋值给gulp变量，然后我们就可以使用它了。

简单的任务如下所示：
```javascript
gulp.task('task-name', function() {
  // Stuff here
});
```
task-name 是给你的任务起的名字，稍后在命令行中执行gulp task-name，将运行该任务。

写个HelloWorld，是这样的：
```javascript
gulp.task('hello', function() {
  console.log('Hello World!');
});
```
命令行中执行
```shell
gulp hello
```


 
 
那么将会输出Hello World!。 够简单吧？
Gulp任务通常都会比这难一丁点，就一丁点。通常会包含两个特定的Gulp方法和一些列Gulp插件。
大概这样：
```javascript
gulp.task('task-name', function () {
  return gulp.src('source-files') // Get source files with gulp.src
    .pipe(aGulpPlugin()) // Sends it through a gulp plugin
    .pipe(gulp.dest('destination')) // Outputs the file in the destination folder
})
```
正如你所见，两个Gulp方法，src,dest，一进一出。下面用编译Sass来举栗子。

# Gulp执行预处理

我们使用gulp-sass插件来编译Sass。安装插件的步骤是这样的：

使用npm install 命令安装

$ npm install gulp-sass --save-dev
在gulpfile中引入插件，用变量保存
```javascript
var gulp = require('gulp');
// Requires the gulp-sass plugin
var sass = require('gulp-sass');
```
在任务中使用
```javascript
gulp.task('sass', function(){
  return gulp.src('source-files')
    .pipe(sass()) // Using gulp-sass
    .pipe(gulp.dest('destination'))
});
```
我们需要给sass任务提供源文件和输出位置。所以我们先在项目中创建app/scss文件夹，里面有个styles.scss文件。这个文件将在gulp.src中用到。
sass处理之后，我们希望它生成css文件并产出到app/css目录下，可以这样写：
```javascript
gulp.task('sass', function(){
  return gulp.src('app/scss/styles.scss')
    .pipe(sass()) // Converts Sass to CSS with gulp-sass
    .pipe(gulp.dest('app/css'))
});
```
测试一下：
```css
// styles.scss
.testing {
  width: percentage(5/7);
}
```
使用Terminal执行gulp sass,你将看到app/css/styles.css文件下会有下面的代码：
```css
/* styles.css */
.testing {
  width: 71.42857%;
}
```

 
styles.css是gulp自动为我们生成的。percentage 是Sass的方法。
使用Sass就这么简单。但是通常我们不止有一个scss文件。这时候可以使用Node通配符。

# Node中的通配符

通配符是一种匹配模式，允许你匹配到多个文件。不止是Node，很多平台都有，有点像正则表达式。

使用通配符，计算机检查文件名和路径进行匹配。

大部分时候，我们只需要用到下面4种匹配模式：

- *.scss ： * 号匹配当前目录任意文件，所以这里 *.scss 匹配当前目录下所有scss文件
- **/*.scss ：匹配当前目录及其子目录下的所有scss文件。
- !not-me.scss ：！号移除匹配的文件，这里将移除not-me.scss
- *.+(scss|sass) ：+号后面会跟着圆括号，里面的元素用|分割，匹配多个选项。这里将匹配scss和sass文件。

那么还是上面的栗子，改造一下：
```javascript
gulp.task('sass', function() {
  return gulp.src('app/scss/**/*.scss') // Gets all files ending with .scss in app/scss and children dirs
    .pipe(sass())
    .pipe(gulp.dest('app/css'))
})
```
任何app下的scss文件，在执行命令之后将生成对应的css文件存放到相应路径。(自动…)

 现在我们能处理多个文件了，但是不想每次都要执行命令，怎么办？Gulp就是为懒人而生的，我们可以使用watch命令，自动检测并执行。

# 监听Sass文件

Gulp提供watch方法给我们，语法如下：
```javascript
// Gulp watch syntax
gulp.watch('files-to-watch', ['tasks', 'to', 'run']);
```
将上面的栗子再改下：
```javascript
// Gulp watch syntax
gulp.watch('app/scss/**/*.scss', ['sass']);
```

通常我们监听的还不只是一个文件，把它变成一个任务：
```javascript
gulp.task('watch', function(){
  gulp.watch('app/scss/**/*.scss', ['sass']);
  // Other watchers
})
```
执行gulp watch命令。

 有了监听，每次修改文件，Gulp都将自动为我们执行任务。

 
还不够，修改完直接帮我刷新浏览器行吗，我不想每次都要手动按Command + R;

# 使用Browser Sync自动刷新

Browser Sync 帮助我们搭建简单的本地服务器并能实时刷新浏览器，它还能 同时刷新多个设备。

新插件？记住！安装，引入，使用。
```javascript
npm install browser-sync --save-dev
```
这里没有gulp-前缀，因为browser-sync支持Gulp，所以没有人专门去搞一个给Gulp用。
```javascript
var browserSync = require('browser-sync');
```
我们创建一个broswerSync任务，我们需要告知它，根目录在哪里。
```javascript
gulp.task('browserSync', function() {
  browserSync({
    server: {
      baseDir: 'app'
    },
  })
})
```
我们稍微修改一下之前的代码，让每次css文件更改都刷新一下浏览器：
```javascript
gulp.task('sass', function() {
  return gulp.src('app/scss/**/*.scss') // Gets all files ending with .scss in app/scss
    .pipe(sass())
    .pipe(gulp.dest('app/css'))
    .pipe(browserSync.reload({
      stream: true
    }))
});
```
现在我们配置好Broswer Sync了，我们需要运行这两个命令。

我们可以在watch任务之前告知Gulp，先把browserSync和Sass任务执行了再说。

语法如下
```javascript
gulp.task('watch', ['array', 'of', 'tasks', 'to', 'complete','before', 'watch'], function (){
  // ...
})
```
应用下来是这样：
```javascript
gulp.task('watch', ['browserSync', 'sass'], function (){
  gulp.watch('app/scss/**/*.scss', ['sass']);
  // Other watchers
})
```
现在你执行gulp watch命令，在执行完browserSync和Sass，才会开始监听。


 
并且现在浏览器的显示的页面为app/index.html (为什么是这个页面，还没有和明白）。你修改了styles.scss之后，浏览器将自动属性页面。

 
不止是scss修改的时候需要刷新浏览器吧？再改改：
```javascript
gulp.task('watch', ['browserSync', 'sass'], function (){
  gulp.watch('app/scss/**/*.scss', ['sass']);
  // Reloads the browser whenever HTML or JS files change
  gulp.watch('app/*.html', browserSync.reload);
  gulp.watch('app/js/**/*.js', browserSync.reload);
});
```

 
到目前为止，我们做了下面三件事：

- 可运转的web开发服务
- 使用Sass预处理器
- 自动刷新浏览器

接下来说说优化方面的技巧
# 优化CSS和JavaScript文件
说到优化的时候，我们需要想到：压缩，拼接。也就是减少体积和HTTP次数。

开发者面临的主要问题是很难按照正确的顺序合并文件。
```html
<body>
  <!-- other stuff -->
  <script src="js/lib/a-library.js"></script>
  <script src="js/lib/another-library.js"></script>
  <script src="js/main.js"></script>
</body>
```
由于文件路径的的不同，使用 https://www.npmjs.com/package/gulp-concat 等插件非常困难。
庆幸的是， gulp-useref 解决了这个问题。
gulp-useref会将多个文件拼接成单一文件，并输出到相应目录。
```html
<!-- build:<type> <path> -->
... HTML Markup, list of script / link tags.
<!-- endbuild -->
```
可以是js,css,或者remove。如果你设为remove,Gulp将不会生成文件。
指定产出路径。
我们想最终产出main.min.js。可以这样写：
```html
<!--build:js js/main.min.js -->
<script src="js/lib/a-library.js"></script>
<script src="js/lib/another-library.js"></script>
<script src="js/main.js"></script>
<!-- endbuild -->
```
我们来安装gulp-useref。
```shell
npm install gulp-useref --save-dev
```
引用

```javascript
var useref = require('gulp-useref');
```
使用起来非常简单：
```javascript
gulp.task('useref', function(){
  return gulp.src('app/*.html')
        .pipe(useref())
        .pipe(gulp.dest('dist'));
});
```
（新版的gulp-useref已经不需要写多余的useref.assets了）

执行useref命令，Gulp将合并三个script标签成一个文件，并保存到dist/js/main.min.js。

合并完之后，我们再来压缩。使用gulp-uglify插件。

安装
```shell
npm install gulp-uglify --save-dev
```
使用
```javascript
// Other requires...
var uglify = require('gulp-uglify');
gulp.task('useref', function(){
  return gulp.src('app/*.html')
    .pipe(uglify()) // Uglifies Javascript files
    .pipe(useref())
    .pipe(gulp.dest('dist'))
});
```

搞定！

注意：执行完useref后，html中的script路径将只剩下main.min.js。如下图所示


 
gulp-useref同样可以用在css上。除了压缩，需要区分，其它内容同js一样。所以我们使用gulp-if来做不同处理。
使用gulp-minify-css压缩css。
```javascript
npm install gulp-if gulp-minify-css --save-dev
```
应用
```javascript
var gulpIf = require('gulp-if');
var minifyCSS = require('gulp-minify-css');

gulp.task('useref', function(){

  return gulp.src('app/*.html')
    // Minifies only if it's a CSS file
    .pipe(gulpIf('*.css', minifyCSS()))
    // Uglifies only if it's a Javascript file
    .pipe(gulpIf('*.js', uglify()))
    .pipe(useref())
    .pipe(gulp.dest('dist'))
});
```
搞定！

再说说如何压缩图片。同样easy。
优化图片
使用gulp-imagemin插件。
```shell
npm install gulp-imagemin --save-dev
```
引入，使用
```javascript
var imagemin = require('gulp-imagemin');
gulp.task('images', function(){
  return gulp.src('app/images/**/*.+(png|jpg|gif|svg)')
  .pipe(imagemin())
  .pipe(gulp.dest('dist/images'))
});
```
（所有的gulp插件都是有相关参数可以配置，如果需要，请自行查看。）

压缩图片可能会占用较长时间，使用 gulp-cache 插件可以减少重复压缩。
```shell
npm install gulp-cache --save-dev
```
引入、使用
```javascript
var cache = require('gulp-cache');

gulp.task('images', function(){
  return gulp.src('app/images/**/*.+(png|jpg|jpeg|gif|svg)')
  // Caching images that ran through imagemin
  .pipe(cache(imagemin({
      interlaced: true
    })))
  .pipe(gulp.dest('dist/images'))
});
```
接下来，我们说说发布流程。

清理生成文件
由于我们是自动生成文件，我们不想旧文件掺杂进来。

使用 del (https://www.npmjs.com/package/del)
```shell
npm install del --save-dev
```
引入、使用
```javascript
var del = require('del');
gulp.task('clean', function() {
  del('dist');
});
```
但是我们又不想图片被删除（图片改动的几率不大）,启用新的任务。
```javascript
gulp.task('clean:dist', function(callback){
  del(['dist/**/*', '!dist/images', '!dist/images/**/*'], callback)
});
```
这个任务会删除，除了images/文件夹，dist下的任意文件。为了知道clean:dist任务什么时候完成，我们需要提供callback参数。

在某些时候我们还是需要清除图片，所以clean任务我们还需要保留。
```javascript
gulp.task('clean', function(callback) {
  del('dist');
  return cache.clearAll(callback);
})
噢，我真的是废话太多了。把我们学到的组合到一块吧！
```

暂时先这样下次继续。。。2017年3月18日 20:36:51



# 参考资料

gulp中文网
http://www.gulpjs.com.cn/

Gulp新手入门教程
http://www.tuicool.com/articles/QzaqAbF

Edits In Multiple Browsers For Free
https://addyosmani.com/blog/browser-sync/




