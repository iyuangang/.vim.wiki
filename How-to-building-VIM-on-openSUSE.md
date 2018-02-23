# Install dependent Libraries
```
sudo zypper install ncurses-devel lua lua-devel \
libcairo2-devel libX11-devel libXpm-devel libXt-devel \
llvm-clang-devel llvm-devel boost-devel ruby-devel \
patterns-openSUSE-devel_python patterns-openSUSE-devel_python3 \
patterns-openSUSE-devel_perl patterns-openSUSE-devel_ruby \
patterns-openSUSE-devel_C_C++
```
# Compile VIM source
```
git clone https://github.com/vim/vim.git
```

```
cd vim
```

```
./configure -h
make clean
git clean -fdx

./configure \
    --prefix=/usr/local \
    --with-features=huge \
    --with-ruby-command=/usr/bin/ruby \
    --with-python-config-dir=/usr/lib64/python2.7/config \
    --with-x \
    --with-compiledby=$USER \
    --enable-multibyte \
    --enable-cscope=yes \
    --enable-perlinterp=yes \
    --enable-rubyinterp=yes \
    --enable-luainterp=yes \
    --enable-pythoninterp=yes \
    --enable-python3interp=yes \
    --enable-tclinterp=yes \
    --enable-gui=auto \
    --enable-gnome-check \
    --enable-xim \
    --enable-fontset
```

```
make -j 16
```

```
sudo make install
```