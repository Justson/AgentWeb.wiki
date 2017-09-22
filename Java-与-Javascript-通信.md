## Java 调 Javascript方法
AgentWeb 对Javascript方法调用做了的封装 ， 只需把一些方法名和参数传入即可调用。
```
//Js 方法
function callByAndroid(name){
      console.log("callByAndroid:"+name)
  }

//Android 端 
mAgentWeb.getJsEntraceAccess().quickCallJs("callByAndroid","AgentWeb"); //第一个参数为方法名, 第二个参数为Js方法的入参
//结果
consoleMessage:callByAndroid:AgentWeb
```
