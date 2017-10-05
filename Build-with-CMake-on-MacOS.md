## Preparation

```
# install clang(xcode) and other necessary dependencies

# install qt
brew install qt
echo 'export PATH="/usr/local/opt/qt/bin:$PATH"' >> ~/.zshrc
brew link qt --force
ln -s /usr/local/Cellar/qt/5.9.1/mkspecs mkspecs
ln -s /usr/local/Cellar/qt/5.9.1/plugins plugins

# install guile 1.8
git clone git@github.com:sadhen/homebrew-sadhen.git
cd homebrew-sadhen
brew install guile@1.8.rb
```

## Compiling
```
git clone git@github.com:texmacs/texmacs.git
cd texmacs/src
mkdir build && cd build
cmake ..
make -j8
make install
```