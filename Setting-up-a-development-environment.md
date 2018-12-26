Chrono is built using [Go 1.11][go]. While you can build with earlier versions, they are not officially supported.

Chrono uses several other technologies during development such as:

- [pre-commit](https://pre-commit.com/) for dealing with Git hooks
- [cucumber] for testing the CLI interface (the [aruba] extension is used as well)
- [mage] for automating common tasks

Make sure you also have Git installed.

Go dependencies is handled by [Go Modules][gomods].

## Installing Go ##

First, visit [Golang's download page][1] and download the appropriate release for your platform.

Next, unzip the downloaded archive and make sure the bin folder is on your `PATH`.

For example, on Ubuntu x64:

```
$ cd ~
$ wget https://dl.google.com/go/go1.11.4.linux-amd64.tar.gz
$ sudo tar -zxvf go1.11.4.linux-amd64.tar.gz -C /usr/local
$ export PATH=$PATH:/usr/local/go/bin
```

Ensure go is installed with `go verion`

## Getting the source ##

Once we have Go installed, let's grab Chrono's source with Git.

``` bash
$ cd ~
$ git clone https://github.com/gochrono/chrono
$ cd ~/chrono
```


## Mage ##

``` bash
$ go get -u -d github.com/magefile/mage
$ cd $GOPATH/src/github.com/magefile/mage
$ go run bootstrap.go
```

Ensure Mage is installed with `mage --version`

## Installing pre-commit ##

First, make sure you have Python 3 installed as well as Pip.

We'll also need `pipenv` to setup a virtual enviroment:
``` bash
$ pip install --user pipenv
```

Next setup the virtual env and install the required packages:
``` bash
$ pipenv install
$ pipenv run pre-commit install
```

## Installing Cucumber & Aruba ##

You'll need a recent version of [Ruby][ruby].  

Once you have Ruby installed, install bundler

``` bash
$ gem install bundler
```

Then we'll install Aruba & Cucumber

``` bash
bundle install --path=vendor
```

We can ensure Cucumber is installed with `bundle exec cucumber --version`


[ruby]: https://www.ruby-lang.org/en/downloads/
[1]: https://golang.org/dl/
[go]: https://golang.org/
[mage]: https://github.com/magefile/mage
[cucumber]: https://github.com/cucumber/cucumber-ruby
[aruba]: https://github.com/cucumber/aruba
[gomods]: https://github.com/golang/go/wiki/Modules