_**sqlite3 patches**_

* Linux: [download](https://mega.nz/file/btsiBbjA#a-Z8bggl-xqLZtkLiLdRI_ldFgHZhWb4snUdNjMDlVo) 
   - `node_modules/sqlite3/lib/binding/napi-v3-linux-x64`
* Windows: [download](https://mega.nz/file/HhsmVb5Y#1w-plE5CY84fxJz5Wh8zk3gD34CacJYQNKeBeT1BGW0) 
   - `node_modules\sqlite3\lib\binding\napi-v3-win32-x64`

_**better_sqlite3 patches**_

* Linux: [download](https://mega.nz/file/a5lQEIQZ#T2w9jB1Dx5ohPKWQiy5-8BbZnpxGh5t9JlQKxtpDJDM) 
* Windows: [download](https://mega.nz/file/X5tQ3KzQ#MiuFyN6116oSlp07fSVQK6-gT9LvXxKh8Dt5lwVzlBE) 
   - `node_modules\better-sqlite3\build\Release`

_requirements_ **javaplugin.properties** :+1:
```
-  jvmLibPath= /usr/lib/jvm/java-version-openjdk-version/jre/lib/amd64/server/libjvm.so
-  mainEventsClass=com.github.newk5.vcmp.nodejs.plugin.ServerEventHandler
-  classPath=/directory/nodejs-vcmp-plugin.jar
-  maxMemory=12m
```

**place the file in the directory given and then restart server.**

