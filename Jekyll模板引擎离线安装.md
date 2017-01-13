#CentOS
## 1、安装ruby
验证ruby版本
```
#ruby -v
ruby 2.0.0p648 (2015-12-16) [x86_64-linux]
```
若ruby版本小于2.3.0，需要升级ruby<br/>
下载ruby官方源码包[https://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.0.tar.gz](https://cache.ruby-lang.org/pub/ruby/2.4/ruby-2.4.0.tar.gz)<br>
解压，安装
```
# tar zxvf ruby-2.4.0.tar.gz
# cd ruby-2.4.0
# ./configure
# make
# sudo make install
```
安装过程稍慢，默认安装路径/usr/local/bin/
```
# cp /usr/local/bin/ruby /usr/bin/  #覆盖原来低版本ruby
# ruby -v
ruby 2.4.0p0 (2016-12-24 revision 57164) [x86_64-linux]
```
## 2、下载并安装jekyll所需gem文件
下载地址：[https://rubygems.org/gems](https://rubygems.org/gems)<br>
gem列表：
```
# gem install liquid-3.0.0.gem 
# gem install kramdown-1.13.2.gem 
# gem install mercenary-0.3.6.gem 
# gem install safe_yaml-1.0.4.gem 
# gem install colorator-1.1.0.gem 
# gem install rouge-1.9.0.gem 
# gem install sass-3.4.23.gem 
# gem install jekyll-sass-converter-1.5.0.gem 
# gem install ffi-1.9.14.gem 
# gem install rb-fsevent-0.9.4.gem 
# gem install rb-inotify-0.9.4.gem 
# gem install listen-3.0.4.gem 
# gem install jekyll-watch-1.5.0.gem 
# gem install forwardable-extended-2.6.0.gem 
# gem install pathutil-0.14.0.gem 
# gem install public_suffix-2.0.5.gem 
# gem install addressable-2.5.0.gem 
# gem install bundler-1.13.7.gem
# gem install jekyll-feed-0.6.0.gem
# gem install jekyll-3.3.1.gem
# gem install minima-2.1.0.gem
```
安装完成后，验证jekyll
```
# jekyll -v
jekyll 3.3.1
```
