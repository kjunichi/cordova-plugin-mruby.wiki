Welcome to the cordova-plugin-mruby wiki!

# WIP

## pre impl

### puts & gets

- http://runstant.com/kjunichi/projects/0a69b00a

### How to access from C to DOM

- WebView#evaluateJavascript

### How to wait inputs

```java
webview.evaluateJavascript("jsGets()", cb);

cordova.getThreadPool().execute(new Runnable() {
  public void run() {
    
    // 
    while (isFinish) {
      try {
        Thread.sleep(100);
      } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
      }
    }
  }
});
```

#### Link

- https://github.com/ongaeshi/RubyPico/blob/46cd2516366e0e9303cd20466990d5aca8101e96/App/mrb_misc.m#L13-L28
- http://qiita.com/kjunichi/items/3cdea65ac3c22563b6e7
- https://github.com/apache/cordova-plugin-dialogs/blob/master/src/android/Notification.java

## API 

```javascript
Mruby.exec(script, stdin, stdout)
```

script: ruby script
stdin: DOM as standard input
stdout: DOM as standard output
