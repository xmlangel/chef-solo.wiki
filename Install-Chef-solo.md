도커를 이용해도 되고, 그렇지 않을경우 수동으로 설치도 가능하다.

```
apt-get install -y build-essential curl openssl language-pack-ko
gpg --keyserver hkp://keys.gnupg.net --recv-keys
curl -sSL https://get.rvm.io | bash -s stable --ruby=2.0.0
locale-gen en_US.UTF-8
update-locale LANG=en_US.UTF-8
apt-get install language-pack-ko
update-locale LANG=en_US.UTF-8
apt-get update -y &&     apt-get install -y --no-install-recommends       curl       git       build-essential       libxml2-dev       libxslt-dev &&     apt-get install -y --no-install-recommends libgecode-dev &&     apt-get clean
apt-get install -y --no-install-recommends       curl       git       build-essential       libxml2-dev       libxslt-dev
apt-get install -y --no-install-recommends libgecode-dev
rm -rf /var/cache/apt/archives/* /var/lib/apt/lists/*
curl -L https://www.opscode.com/chef/install.sh | bash &&     echo 'gem: --no-ri --no-rdoc' > ~/.gemrc
USE_SYSTEM_GECODE=1 /opt/chef/embedded/bin/gem install berkshelf
USE_SYSTEM_GECODE=1 /opt/chef/embedded/bin/gem install knife-solo
USE_SYSTEM_GECODE=1 /opt/chef/embedded/bin/gem install knife-solo_data_bag
USE_SYSTEM_GECODE=1 /opt/chef/embedded/bin/gem install berkshelf --no-ri --no-rdoc
rm -rf /tmp/* /var/tmp/*
knife configure
chef-solo
```