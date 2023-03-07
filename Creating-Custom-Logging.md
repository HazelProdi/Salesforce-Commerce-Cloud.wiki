1. On Business Manager, Navigate to **Administration > Operations > Custom Log Settings**.
2. Enter **Log Category** and Select **Log Level**. 

![image](https://user-images.githubusercontent.com/55349500/223387625-c918246f-1b41-4001-b364-ffd09a787b63.png)

3. Click **Add**.
4. Click **Save**.
5. Modify your code.

* On Your VSCode, require Logger Class: 

`var Logger = require("dw/system/Logger").getLogger("myCustomLog"," myCustomLog ");`

* Use Logger Class:

`Logger.debug(`LOG===>>>: ${isExists}`);`

