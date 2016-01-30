Even though it is correctly marked as a dependency, before we install `cpp-ethereum` we have to [workaround a bug in the qt5 build](https://bugreports.qt.io/browse/QTBUG-50155). First, install `qt5` with


    brew uninstall --force qt
    brew uninstall qt5
    brew install --with-d-bus qt5
    brew linkapps qt5

Add the `--verbose` tag if you don't like staring at terminals working away with no output.   This might take **4 hours or so**, based on our experience.  Then, to fix the bug:

```
cd /usr/local/Cellar/qt5/5.5.1_2/Frameworks/QtWebEngineCore.framework/Versions/5/Helpers
chmod 744 ./QtWebEngineProcess.app/Contents/MacOS/QtWebEngineProcess
/usr/local/Cellar/qt5/5.5.1_2/bin/macdeployqt QtWebEngineProcess.app -executable=./QtWebEngineProcess.app/Contents/MacOS/QtWebEngineProcess
```

See [homebrew-ethereum#46](https://github.com/ethereum/homebrew-ethereum/issues/46) for more information on this issue.
