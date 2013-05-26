https://community.rapid7.com/community/metasploit/blog/2013/05/20/git-clone-metasploit-dont-svn-checkout
https://github.com/rapid7/metasploit-framework/wiki/Setting-Up-a-Metasploit-Development-Environment

**Warning, because of factory_girl gem module, ruby9 is mandatory**

```
git clone --depth=1 git://github.com/rapid7/metasploit-framework metasploit
cd metasploit
gem install bundle
bundle install
```