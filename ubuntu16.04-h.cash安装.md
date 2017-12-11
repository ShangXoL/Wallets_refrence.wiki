https://github.com/HcashOrg/hcashd 

更新源：sudo apt-get update

环境变量配置
cat << ! >> ~/.bashrc
> export GOPATH=\$HOME/gopath
> export PATH=\$GOPATH:\$GOPATH/bin:\$PATH
> !
（需要重新打开窗口）source ~/.bashrc # To reload the settings and get the newly set ones # Or open

apt-get install git-core

整个安装可能问题较多，请耐心