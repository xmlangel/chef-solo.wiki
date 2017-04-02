도커를 이용해도 되고, 그렇지 않을경우 수동으로 설치도 가능하다.

#ruby
```
RUBY_MAJOR_MINOR_VERSION=2.4
RUBY_VERSION=2.4.0
RUBY_TARBALL_SHA512=bef7bb53f63fb74073d071cc125fb67b273ed0779ef43c2d2969089b9ca21fff1bd012281c5b748f7a3c24dd26e71730d7248c05a01cb23ab2089eb4d02115fe
GEM_HOME=/usr/local/lib/ruby/gems/${RUBY_MAJOR_MINOR_VERSION}.0
LANG=en_US.UTF-8

echo 'gem: --no-document' > /usr/local/etc/gemrc && \
  echo 'locales locales/locales_to_be_generated multiselect en_US.UTF-8 UTF-8' | debconf-set-selections && \
  echo 'locales locales/default_environment_locale select en_US.UTF-8' | debconf-set-selections

apt-get -qq update && \
  DEBIAN_FRONTEND=noninteractive apt-get -qy --no-install-recommends install \
    build-essential \
    ca-certificates \
    curl \
    libffi-dev \
    libreadline6-dev \
    libssl-dev \
    libyaml-dev \
    locales \
    zlib1g-dev && \
  curl -s -O https://cache.ruby-lang.org/pub/ruby/$RUBY_MAJOR_MINOR_VERSION/ruby-$RUBY_VERSION.tar.bz2 && \
  [ $(sha512sum ruby-$RUBY_VERSION.tar.bz2 | awk '{ print $1 }') = $RUBY_TARBALL_SHA512 ] && \
  tar -jxf ruby-$RUBY_VERSION.tar.bz2 && \
  cd ruby-$RUBY_VERSION && \
  ./configure --disable-install-doc && \
  make -j$(nproc) && \
  make install && \
  gem update --system && \
  cd .. && \
  rm -rf ruby-$RUBY_VERSION ruby-$RUBY_VERSION.tar.bz2 /tmp/* /var/tmp/* && \
  apt-get -qy clean autoclean autoremove && \
  rm -rf /var/lib/{apt,dpkg,cache,log}/
```
#chef
```
curl -L https://www.opscode.com/chef/install.sh | bash &&     echo 'gem: --no-ri --no-rdoc' > ~/.gemrc
gem install bundler
gem install berkshelf
gem install knife-solo
gem install knife-solo_data_bag
gem install berkshelf --no-ri --no-rdoc
rm -rf /tmp/* /var/tmp/*
(echo;echo;echo;echo;echo;echo;) | knife configure
knife solo

chef-solo
```