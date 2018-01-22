# [Maven](https://maven.apache.org/)
## Install
1. Unpack the archive where you would like to store the binaries, e.g.:
```
tar zxvf apache-maven-3.x.y.tar.gz -C /usr/local/
```
2. A directory called "apache-maven-3.x.y" will be created in /usr/local/
3. Add the bin directory to your PATH, e.g.:
```
//if unpacked in another directory change /usr/local/ to actual path
export PATH=/usr/local/apache-maven-3.x.y/bin:$PATH

//Windows Powershell
$env:PATH="C:\apache-maven-3.x.y\bin;$($env:Path)"
```
4. Run "mvn --version" to verify that it is correctly installed.

## [Tutorial](http://www.vogella.com/tutorials/ApacheMaven/article.html)