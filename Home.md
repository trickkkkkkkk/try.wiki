##蓝牙打卡上报数据文档

    { 
      "blepunch": {  
        "bleidentity": {
          "DeviceNum": 1,
          "MAC": [
            "A4:34:F1:7B:26:B2"
          ]
        },
        "gps": {
          "altitude": 126,
          "latitude": 40.040511,
          "longitude": 116.432623
        }
      },
      "temp":×××
    }  

| 字段 |数据类型|备注|
|---|---|---|
|blepunch|json|蓝牙打卡功能点定义|
|bleidentity||蓝牙打卡信息字段|
|DeviceNum|int|扫描蓝牙设备数量|
|MAC|字符串数组|蓝牙设备mac|
|gps||地理位置信息字段|
|altitude|double|海拔高度|
|latitude|double|纬度|
|longitude|double|经度|
|temp|int|温度|
