## 安装 Power BI Desktop
1. 下载地址：https://learn.microsoft.com/zh-cn/power-bi/fundamentals/desktop-get-the-desktop
2. 安装后截图：   
![image](https://github.com/user-attachments/assets/f0046c4f-ca58-4cee-a7ba-4bb95cf1ceda)


## 安装 MySQL ODBC 5.1 Driver
1. 下载地址：https://downloads.mysql.com/archives/c-odbc/
2. 下载截图：   
![image](https://github.com/user-attachments/assets/f41135a1-ec73-40ae-a003-6eeaf2963bf3)

3. 安装后可在 ODBC数据源管理程序（64位）查看，详见截图：   
![image](https://github.com/user-attachments/assets/7530c05b-4a55-4b0a-a9db-fb53fcdf42bc)


## 安装 AnalyticDB MySQL Connector
1. 将名为AnalyticDB.MySQL.mez 的连接器文件放入本地 [Documents]\Microsoft Power BI Desktop\Custom Connectors 文件夹中。 如果此文件夹不存在，请创建它。

![image](https://github.com/user-attachments/assets/c1e2b074-f270-47b6-bdb5-fa07ff61a370)

2. 调整数据扩展插件安全设置，请在 Power BI Desktop 中依次选择 “文件”>“选项和设置”>“选项”>“安全性”。
3. 在“数据扩展”下，选择 “(不推荐)允许加载任何扩展而不经过验证或发出警告”。
4. 选择“确定”，然后重启 Power BI Desktop。    
![image](https://github.com/user-attachments/assets/bfce76a6-45f0-4147-848b-a8cadebc3949)



## 使用 AnalyticDB MySQL Connector
1. 点击 “Get data” / “More...” 或者 “Get data from another source”   
![image](https://github.com/user-attachments/assets/426374ee-bc35-41f9-b050-79174830f894)

2. 在弹出的对话框中搜索并选择“AnalyticDB MySQL”，然后点击“Connect”   
![image](https://github.com/user-attachments/assets/2cfc4ce6-1e2c-4f23-adc0-5694043667d8)

3. 弹出的对话框点击 “Continue”   
![image](https://github.com/user-attachments/assets/2d2eac4f-69d1-449a-89c4-7ad15f0cb39f)

4. 填写ADB连接相关信息，点击“OK”
    a. Server：ADB地址+端口，*必填*
    b. Database：登录时指定的默认DB名称，可选
    c. 超时参数，均为可选，默认空值代表不指定，根据业务需要填写恰当的值
        i. Connection timeout in seconds：连接超时秒数，比如 10
        ii. Read timeout in seconds：读超时秒数，比如 60
        iii. Write timeout in seconds：写超时秒数，比如 60
    d. Data Connectivity mode：根据需要选择Import或DirectQuery模式

![image](https://github.com/user-attachments/assets/cbe55360-ca46-4ecb-9af5-47bc8b3ea9f7)

5. 在弹出的Navigator中选择需要的数据表，右侧预览数据，最后点击“Load”

![image](https://github.com/user-attachments/assets/14981e44-8705-4b51-9044-2e8462b6fcfe)

6. 选择一个可视化组件，勾选数据字段，配置Values

![image](https://github.com/user-attachments/assets/d4731708-4d24-4e80-8735-a494be374a6b)



## 配置 on-premises data gateway 

1. 下载地址：https://www.microsoft.com/en-us/power-platform/products/power-bi/gateway
2. 需要下载标准模式才支持DirectQuery

![image](https://github.com/user-attachments/assets/a728d136-ece3-49ff-a4cf-91f50a179abc)

3. 配置参考文档： https://learn.microsoft.com/zh-cn/power-bi/connect-data/service-gateway-custom-connectors

![image](https://github.com/user-attachments/assets/64f03c2a-4ead-436d-8edd-a9e46e97c769)

