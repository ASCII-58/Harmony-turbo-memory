---
title: Sensor-模块-C API-Sensor Service Kit（传感器服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_sensor
generated: '2025-10-18 12:29:45'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

提供API来使用常见的传感器特性。例如，调用API来获取传感器和订阅或取消订阅传感器数据。

提供标准的开放api，定义常用传感器属性。

**起始版本**：11

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 文件

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [oh_sensor.h](oh_sensor_8h.md) | 声明操作传感器的API，包括获取传感器信息和订阅取消订阅传感器数据。 |
| [oh_sensor_type.h](oh_sensor_type_8h.md) | 定义常用传感器属性。 |

### 类型定义

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Sensor_Type](_sensor.md#sensor_type) | 枚举传感器类型。 |
| [Sensor_Result](_sensor.md#sensor_result) | 定义传感器错误码。 |
| [Sensor_Accuracy](_sensor.md#sensor_accuracy) | 枚举传感器上报的数据的精度级别。 |
| [Sensor_Info](_sensor.md#sensor_info) | 定义传感器信息。 |
| [Sensor_Event](_sensor.md#sensor_event) | 定义传感器数据信息。 |
| [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) | 定义传感器订阅ID，唯一标识传感器。 |
| [Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute) | 定义传感器订阅属性。 |
| void ([\*Sensor_EventCallback](_sensor.md#sensor_eventcallback)) ([Sensor_Event](_sensor.md#sensor_event) \*event) | 定义用于传感器数据的回调函数。 |
| [Sensor_Subscriber](_sensor.md#sensor_subscriber) | 定义传感器订阅者信息。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Sensor_Type](_sensor.md#sensor_type) {  SENSOR_TYPE_ACCELEROMETER = 1,  SENSOR_TYPE_GYROSCOPE = 2,  SENSOR_TYPE_AMBIENT_LIGHT = 5,  SENSOR_TYPE_MAGNETIC_FIELD = 6,  SENSOR_TYPE_BAROMETER = 8,  SENSOR_TYPE_HALL = 10,  SENSOR_TYPE_PROXIMITY = 12,  SENSOR_TYPE_ORIENTATION = 256,  SENSOR_TYPE_GRAVITY = 257,  SENSOR_TYPE_LINEAR_ACCELERATION = 258,  SENSOR_TYPE_ROTATION_VECTOR = 259,  SENSOR_TYPE_GAME_ROTATION_VECTOR = 262,  SENSOR_TYPE_PEDOMETER_DETECTION = 265,  SENSOR_TYPE_PEDOMETER = 266,  SENSOR_TYPE_HEART_RATE = 278  } | 枚举传感器类型。 |
| [Sensor_Result](_sensor.md#sensor_result) {  SENSOR_SUCCESS = 0,  SENSOR_PERMISSION_DENIED = 201,  SENSOR_PARAMETER_ERROR = 401,  SENSOR_SERVICE_EXCEPTION = 14500101  } | 定义传感器错误码。 |
| [Sensor_Accuracy](_sensor.md#sensor_accuracy) {  SENSOR_ACCURACY_UNRELIABLE = 0,  SENSOR_ACCURACY_LOW = 1,  SENSOR_ACCURACY_MEDIUM = 2,  SENSOR_ACCURACY_HIGH = 3  } | 枚举传感器上报数据的精度级别。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OH_Sensor_GetInfos](_sensor.md#oh_sensor_getinfos)([Sensor_Info](_sensor.md#sensor_info) \*\*infos, uint32_t \*count) | 获取设备上所有传感器的信息。 |
| [OH_Sensor_Subscribe](_sensor.md#oh_sensor_subscribe)(const [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) \*id, const [Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute) \*attribute, const [Sensor_Subscriber](_sensor.md#sensor_subscriber) \*subscriber) | 订阅传感器数据。系统将以指定的频率向用户上报传感器数据。  订阅加速度传感器，需要申请ohos.permission.ACCELEROMETER权限；  订阅陀螺仪传感器，需要申请ohos.permission.GYROSCOPE权限；  订阅计步器相关传感器时，需要申请ohos.permission.ACTIVITY_MOTION权限；  订阅与健康相关的传感器时，比如心率传感器需要申请ohos.permission.READ_HEALTH_DATA权限，否则订阅失败;  订阅其余传感器不需要申请权限。 |
| [OH_Sensor_Unsubscribe](_sensor.md#oh_sensor_unsubscribe)(const [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) \*id, const [Sensor_Subscriber](_sensor.md#sensor_subscriber) \*subscriber) | 取消订阅传感器数据。  取消订阅加速度计传感器，需要申请ohos.permission.ACCELEROMETER权限；  取消订阅陀螺仪传感器，需要申请ohos.permission.GYROSCOPE权限；  取消订阅计步器相关传感器时，需要申请ohos.permission.ACTIVITY_MOTION权限；  取消订阅与健康相关的传感器时，需要申请ohos.permission.READ_HEALTH_DATA权限，否则取消订阅失败。  取消订阅其余传感器不需要申请权限。 |
| [OH_Sensor_CreateInfos](_sensor.md#oh_sensor_createinfos)(uint32_t count) | 用给定的数字创建一个实例数组，请参考[Sensor_Info](_sensor.md#sensor_info)。 |
| [OH_Sensor_DestroyInfos](_sensor.md#oh_sensor_destroyinfos)([Sensor_Info](_sensor.md#sensor_info) \*\*sensors, uint32_t count) | 销毁实例数组并回收内存，请参考[Sensor_Info](_sensor.md#sensor_info)。 |
| [OH_SensorInfo_GetName](_sensor.md#oh_sensorinfo_getname)([Sensor_Info](_sensor.md#sensor_info) \*sensor, char \*sensorName, uint32_t \*length) | 获取传感器名称。 |
| [OH_SensorInfo_GetVendorName](_sensor.md#oh_sensorinfo_getvendorname)([Sensor_Info](_sensor.md#sensor_info)\* sensor, char \*vendorName, uint32_t \*length) | 获取传感器的厂商名称。 |
| [OH_SensorInfo_GetType](_sensor.md#oh_sensorinfo_gettype)([Sensor_Info](_sensor.md#sensor_info)\* sensor, [Sensor_Type](_sensor.md#sensor_type) \*sensorType) | 获取传感器类型。 |
| [OH_SensorInfo_GetResolution](_sensor.md#oh_sensorinfo_getresolution)([Sensor_Info](_sensor.md#sensor_info)\* sensor, float \*resolution) | 获取传感器分辨率。 |
| [OH_SensorInfo_GetMinSamplingInterval](_sensor.md#oh_sensorinfo_getminsamplinginterval)([Sensor_Info](_sensor.md#sensor_info)\* sensor, int64_t \*minSamplingInterval) | 获取传感器的最小数据上报间隔。 |
| [OH_SensorInfo_GetMaxSamplingInterval](_sensor.md#oh_sensorinfo_getmaxsamplinginterval)([Sensor_Info](_sensor.md#sensor_info)\* sensor, int64_t \*maxSamplingInterval) | 获取传感器的最大数据上报间隔时间。 |
| [OH_SensorEvent_GetType](_sensor.md#oh_sensorevent_gettype)([Sensor_Event](_sensor.md#sensor_event)\* sensorEvent, [Sensor_Type](_sensor.md#sensor_type) \*sensorType) | 获取传感器类型。 |
| [OH_SensorEvent_GetTimestamp](_sensor.md#oh_sensorevent_gettimestamp)([Sensor_Event](_sensor.md#sensor_event)\* sensorEvent, int64_t \*timestamp) | 获取传感器数据的时间戳。 |
| [OH_SensorEvent_GetAccuracy](_sensor.md#oh_sensorevent_getaccuracy)([Sensor_Event](_sensor.md#sensor_event)\* sensorEvent, Sensor_Accuracy \*accuracy) | 获取传感器数据的精度。 |
| [OH_SensorEvent_GetData](_sensor.md#oh_sensorevent_getdata)([Sensor_Event](_sensor.md#sensor_event)\* sensorEvent, float \*\*data, uint32_t \*length) | 获取传感器数据。  数据的长度和内容依赖于监听的传感器类型，传感器上报的数据格式如下：  1.SENSOR_TYPE_ACCELEROMETER:data[0]、data[1]、data[2]分别表示设备x、y、z轴的加速度分量，单位m/s²；  2.SENSOR_TYPE_GYROSCOPE:data[0]、data[1]、data[2]分别表示设备x、y、z轴的旋转角速度，单位弧度/s；  3.SENSOR_TYPE_AMBIENT_LIGHT:data[0]表示环境光强度，单位lux；从API Version 12开始，将返回两个额外的数据，其中data[1]表示色温，单位kelvin；data[2]表示红外亮度，单位cd/m²；  4. SENSOR_TYPE_MAGNETIC_FIELD:data[0]、data[1]、data[2]分别表示设备x、y、z轴的地磁分量，单位微特斯拉；  5.SENSOR_TYPE_BAROMETER:data[0]表示气压值，单位hPa；  6.SENSOR_TYPE_HALL:data[0]表示皮套吸合状态，0表示打开，大于0表示吸附；  7.SENSOR_TYPE_PROXIMITY:data[0]表示接近状态，0表示接近，大于0表示远离；  8.SENSOR_TYPE_ORIENTATION:data[0]、data[1]、data[2]分别表示设备绕z、x、y轴的角度，单位度；  9.SENSOR_TYPE_GRAVITY:data[0]、data[1]、data[2]分别表示设备x、y、z轴的重力加速度分量，单位m/s²；  10.SENSOR_TYPE_ROTATION_VECTOR:data[0]、data[1]、data[2]分别表示设备x、y、z轴的旋转角度，单位度，data[3]表示旋转向量元素；  11.SENSOR_TYPE_PEDOMETER_DETECTION:data[0]表示计步检测状态，1表示检测到了步数变化；  12.SENSOR_TYPE_PEDOMETER:data[0]表示步数；  13.SENSOR_TYPE_HEART_RATE:data[0]表示心率数值；  14.SENSOR_TYPE_LINEAR_ACCELERATION:从API Version 13开始支持，data[0]、data[1]、data[2]分别表示绕设备的x、y、z的线性加速度，单位m/s²；  15.SENSOR_TYPE_GAME_ROTATION_VECTOR:从API Version 13开始支持，data[0]、data[1]、data[2]分别表示设备分别围绕x、y、z的旋转角度，单位为度，data[3]表示旋转向量。 |
| [OH_Sensor_CreateSubscriptionId](_sensor.md#oh_sensor_createsubscriptionid)(void) | 创建一个[Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid)实例。 |
| [OH_Sensor_DestroySubscriptionId](_sensor.md#oh_sensor_destroysubscriptionid)([Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) \*id) | 销毁[Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid)实例并回收内存。 |
| [OH_SensorSubscriptionId_GetType](_sensor.md#oh_sensorsubscriptionid_gettype)([Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) \*id, [Sensor_Type](_sensor.md#sensor_type) \*sensorType) | 获取传感器类型。 |
| [OH_SensorSubscriptionId_SetType](_sensor.md#oh_sensorsubscriptionid_settype)([Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid)\* id, const [Sensor_Type](_sensor.md#sensor_type) sensorType) | 设置传感器类型。 |
| [OH_Sensor_CreateSubscriptionAttribute](_sensor.md#oh_sensor_createsubscriptionattribute)(void) | 创建[Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute)实例。 |
| [OH_Sensor_DestroySubscriptionAttribute](_sensor.md#oh_sensor_destroysubscriptionattribute)([Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute) \*attribute) | 销毁[Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute)实例并回收内存。 |
| [OH_SensorSubscriptionAttribute_SetSamplingInterval](_sensor.md#oh_sensorsubscriptionattribute_setsamplinginterval)([Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute)\* attribute, const int64_t samplingInterval) | 设置传感器数据上报间隔。 |
| [OH_SensorSubscriptionAttribute_GetSamplingInterval](_sensor.md#oh_sensorsubscriptionattribute_getsamplinginterval) ([Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute)\* attribute, int64_t \*samplingInterval) | 获取传感器数据上报间隔。 |
| [OH_Sensor_CreateSubscriber](_sensor.md#oh_sensor_createsubscriber)(void) | 创建一个[Sensor_Subscriber](_sensor.md#sensor_subscriber)实例。 |
| [OH_Sensor_DestroySubscriber](_sensor.md#oh_sensor_destroysubscriber)([Sensor_Subscriber](_sensor.md#sensor_subscriber) \*subscriber) | 销毁[Sensor_Subscriber](_sensor.md#sensor_subscriber)实例并回收内存。 |
| [OH_SensorSubscriber_SetCallback](_sensor.md#oh_sensorsubscriber_setcallback)([Sensor_Subscriber](_sensor.md#sensor_subscriber)\* subscriber, const [Sensor_EventCallback](_sensor.md#sensor_eventcallback) callback) | 设置一个回调函数来上报传感器数据。 |
| [OH_SensorSubscriber_GetCallback](_sensor.md#oh_sensorsubscriber_getcallback)([Sensor_Subscriber](_sensor.md#sensor_subscriber)\* subscriber, [Sensor_EventCallback](_sensor.md#sensor_eventcallback) \*callback) | 获取用于上报传感器数据的回调函数。 |

## 类型定义说明

支持设备PhonePC/2in1TabletTVWearable

### Sensor_Accuracy

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Sensor_Accuracy Sensor_Accuracy
```

**描述**：

枚举传感器上报的数据的精度级别。

**起始版本**：11

### Sensor_Event

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Sensor_Event Sensor_Event
```

**描述**：

定义传感器数据信息。

**起始版本**：11

### Sensor_EventCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. typedef void(*Sensor_EventCallback)(Sensor_Event *event)
```

**描述**：

定义用于上报传感器数据的回调函数。

**起始版本**：11

### Sensor_Info

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Sensor_Info Sensor_Info
```

**描述**：

定义传感器信息。

**起始版本**：11

### Sensor_Result

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Sensor_Result Sensor_Result
```

**描述**：

定义传感器错误码。

**起始版本**：11

### Sensor_Subscriber

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Sensor_Subscriber Sensor_Subscriber
```

**描述**：

定义传感器订阅者信息。

**起始版本**：11

### Sensor_SubscriptionAttribute

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Sensor_SubscriptionAttribute Sensor_SubscriptionAttribute
```

**描述**：

定义传感器订阅属性。

**起始版本**：11

### Sensor_SubscriptionId

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef struct Sensor_SubscriptionId Sensor_SubscriptionId
```

**描述**：

定义传感器订阅ID，唯一标识传感器。

**起始版本**：11

### Sensor_Type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. typedef enum Sensor_Type Sensor_Type
```

**描述**：

枚举传感器类型。

**起始版本**：11

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### Sensor_Accuracy

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Sensor_Accuracy
```

**描述**：

枚举传感器上报的数据的精度级别。

**起始版本**：11

| 枚举值 | 描述 |
| --- | --- |
| SENSOR_ACCURACY_UNRELIABLE | 传感器数据不可靠。有可能传感器不与设备接触而进行测量。 |
| SENSOR_ACCURACY_LOW | 传感器数据精度较低。数据在使用前必须根据环境进行校准。 |
| SENSOR_ACCURACY_MEDIUM | 传感器数据处于中等精度水平。建议用户在使用前根据实际环境进行数据校准。 |
| SENSOR_ACCURACY_HIGH | 传感器数据具有很高的精度。数据可以直接使用。 |

### Sensor_Result

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Sensor_Result
```

**描述**：

定义传感器错误码。

**起始版本**：11

| 枚举值 | 描述 |
| --- | --- |
| SENSOR_SUCCESS | 操作成功。 |
| SENSOR_PERMISSION_DENIED | 权限验证失败。 |
| SENSOR_PARAMETER_ERROR | 参数检查失败。例如，没有传入强制参数，或者传入的参数类型不正确。 |
| SENSOR_SERVICE_EXCEPTION | 传感器服务异常。 |

### Sensor_Type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum Sensor_Type
```

**描述**：

枚举传感器类型。

**起始版本**：11

| 枚举值 | 描述 |
| --- | --- |
| SENSOR_TYPE_ACCELEROMETER | 加速度传感器。 |
| SENSOR_TYPE_GYROSCOPE | 陀螺仪传感器。 |
| SENSOR_TYPE_AMBIENT_LIGHT | 环境光传感器。 |
| SENSOR_TYPE_MAGNETIC_FIELD | 地磁传感器。 |
| SENSOR_TYPE_BAROMETER | 气压传感器。 |
| SENSOR_TYPE_HALL | 霍尔传感器。 |
| SENSOR_TYPE_PROXIMITY | 接近光传感器。 |
| SENSOR_TYPE_ORIENTATION | 方向传感器。 |
| SENSOR_TYPE_GRAVITY | 重力传感器。 |
| SENSOR_TYPE_ROTATION_VECTOR | 旋转矢量传感器。 |
| SENSOR_TYPE_PEDOMETER_DETECTION | 计步器检测传感器。 |
| SENSOR_TYPE_PEDOMETER | 计步器传感器。 |
| SENSOR_TYPE_HEART_RATE | 心率传感器。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Sensor_CreateInfos()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. Sensor_Info **OH_Sensor_CreateInfos(uint32_t count)
```

**描述**：

用给定的数字创建一个实例数组，请参考 [Sensor_Info](_sensor.md#sensor_info)。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| count | 要创建的实例的数量，请参考 [Sensor_Info](_sensor.md#sensor_info)。 |

**返回**：

如果操作成功，返回指向 [Sensor_Info](_sensor.md#sensor_info) 实例数组的双指针；否则返回**NULL**。

### OH_Sensor_CreateSubscriber()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. Sensor_Subscriber *OH_Sensor_CreateSubscriber(void)
```

**描述**：

创建一个 [Sensor_Subscriber](_sensor.md#sensor_subscriber) 实例。

**起始版本**：11

**返回**：

如果操作成功，返回指向 [Sensor_Subscriber](_sensor.md#sensor_subscriber) 实例的指针；否则返回**NULL**。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";

8. static napi_value CreateSubscriber(napi_env env, napi_callback_info info) {
9. Sensor_Result ret;
10. // 创建Sensor_Subscriber实例
11. Sensor_Subscriber *subscriberTemp = OH_Sensor_CreateSubscriber();
12. if (subscriberTemp == nullptr) {
13. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_CreateSubscriber failed");
14. ret = SENSOR_SERVICE_EXCEPTION;
15. } else {
16. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_CreateSubscriber successful");
17. ret = SENSOR_SUCCESS;
18. }
19. // 销毁Sensor_Subscriber实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁
20. if (subscriberTemp != nullptr) {
21. OH_Sensor_DestroySubscriber(subscriberTemp);
22. }
23. napi_value result;
24. napi_create_int32(env, ret, &result);
25. return result;
26. }
```

### OH_Sensor_CreateSubscriptionAttribute()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. Sensor_SubscriptionAttribute *OH_Sensor_CreateSubscriptionAttribute(void)
```

**描述**：

创建 [Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute) 实例。

**起始版本**：11

**返回**：

如果操作成功，返回指向 [Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute) 实例的指针；否则返回**NULL**。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";

8. static napi_value CreateSubscriptionAttribute(napi_env env, napi_callback_info info) {
9. Sensor_Result ret;
10. // 创建Sensor_SubscriptionAttribute实例
11. Sensor_SubscriptionAttribute *attr = OH_Sensor_CreateSubscriptionAttribute();
12. if (attr == nullptr) {
13. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_CreateSubscriptionAttribute failed");
14. ret =  SENSOR_SERVICE_EXCEPTION;
15. } else {
16. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_CreateSubscriptionAttribute successful");
17. ret = SENSOR_SUCCESS;
18. }
19. // 销毁Sensor_SubscriptionAttribute实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁
20. if (attr != nullptr) {
21. OH_Sensor_DestroySubscriptionAttribute(attr);
22. }
23. napi_value result;
24. napi_create_int32(env, ret, &result);
25. return result;
26. }
```

### OH_Sensor_CreateSubscriptionId()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. Sensor_SubscriptionId *OH_Sensor_CreateSubscriptionId(void)
```

**描述**：

创建一个 [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) 实例。

**起始版本**：11

**返回**：

如果操作成功，返回指向 [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) 实例的指针；否则返回**NULL**。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";

8. static napi_value CreateSubscriptionId(napi_env env, napi_callback_info info) {
9. Sensor_Result ret;
10. // 创建Sensor_SubscriptionId实例
11. Sensor_SubscriptionId *id = OH_Sensor_CreateSubscriptionId();
12. if (id == nullptr) {
13. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_CreateSubscriptionId failed");
14. ret = SENSOR_SERVICE_EXCEPTION;
15. } else {
16. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_CreateSubscriptionId successful");
17. ret = SENSOR_SUCCESS;
18. }
19. // 销毁Sensor_SubscriptionId实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁
20. if (id != nullptr) {
21. OH_Sensor_DestroySubscriptionId(id);
22. }
23. napi_value result;
24. napi_create_int32(env, ret, &result);
25. return result;
26. }
```

### OH_Sensor_DestroyInfos()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_Sensor_DestroyInfos(Sensor_Info **sensors, uint32_t count)
```

**描述**：

销毁实例数组并回收内存，请参考 [Sensor_Info](_sensor.md#sensor_info)。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensors | 指向 [Sensor_Info](_sensor.md#sensor_info) 实例数组的双指针。 |
| count | 要销毁的 [Sensor_Info](_sensor.md#sensor_info) 实例的数量。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_Sensor_DestroySubscriber()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_Sensor_DestroySubscriber(Sensor_Subscriber *subscriber)
```

**描述**：

销毁 [Sensor_Subscriber](_sensor.md#sensor_subscriber) 实例并回收内存。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| subscriber | 指向 [Sensor_Subscriber](_sensor.md#sensor_subscriber) 实例的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";

8. static napi_value DestroySubscriber(napi_env env, napi_callback_info info) {
9. // 创建Sensor_Subscriber实例。
10. Sensor_Subscriber *subscriberTemp = OH_Sensor_CreateSubscriber();
11. // 销毁Sensor_Subscriber实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁。
12. int32_t ret = OH_Sensor_DestroySubscriber(subscriberTemp);
13. if (ret != SENSOR_SUCCESS) {
14. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_DestroySubscriber failed");
15. } else {
16. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_DestroySubscriber successful");
17. }
18. napi_value result;
19. napi_create_int32(env, ret, &result);
20. return result;
21. }
```

### OH_Sensor_DestroySubscriptionAttribute()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_Sensor_DestroySubscriptionAttribute(Sensor_SubscriptionAttribute *attribute)
```

**描述**：

销毁 [Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute) 实例并回收内存。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| attribute | 指向 [Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute) 实例的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";

8. static napi_value DestroySubscriptionAttribute(napi_env env, napi_callback_info info) {
9. // 创建Sensor_SubscriptionAttribute实例。
10. Sensor_SubscriptionAttribute *attr = OH_Sensor_CreateSubscriptionAttribute();
11. if (attr == nullptr) {
12. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_CreateSubscriptionAttribute failed");
13. return nullptr;
14. }
15. // 销毁Sensor_SubscriptionAttribute实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁。
16. int32_t ret = OH_Sensor_DestroySubscriptionAttribute(attr);
17. if (ret != SENSOR_SUCCESS) {
18. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_DestroySubscriptionAttribute failed");
19. } else {
20. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_DestroySubscriptionAttribute successful");
21. }
22. napi_value result;
23. napi_create_int32(env, ret, &result);
24. return result;
25. }
```

### OH_Sensor_DestroySubscriptionId()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_Sensor_DestroySubscriptionId(Sensor_SubscriptionId *id)
```

**描述**：

销毁 [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) 实例并回收内存。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| id | 指向 [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid) 实例的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";

8. static napi_value DestroySubscriptionId(napi_env env, napi_callback_info info) {
9. // 创建Sensor_SubscriptionId实例。
10. Sensor_SubscriptionId *id = OH_Sensor_CreateSubscriptionId();
11. // 销毁Sensor_SubscriptionId实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁。
12. int32_t ret = OH_Sensor_DestroySubscriptionId(id);
13. if (ret != SENSOR_SUCCESS) {
14. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_DestroySubscriptionId failed");
15. } else {
16. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_DestroySubscriptionId successful");
17. }
18. napi_value result;
19. napi_create_int32(env, ret, &result);
20. return result;
21. }
```

### OH_Sensor_GetInfos()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. Sensor_Result OH_Sensor_GetInfos(Sensor_Info **infos, uint32_t *count)
```

**描述**：

获取设备上所有传感器的信息。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| infos | 双指针指向设备上所有传感器的信息。请参考 [Sensor_Info](_sensor.md#sensor_info)。 |
| count | 指向设备上传感器数量的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_Sensor_Subscribe()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Sensor_Result OH_Sensor_Subscribe(const Sensor_SubscriptionId *id, const Sensor_SubscriptionAttribute *attribute, const Sensor_Subscriber *subscriber)
```

**描述**：

订阅传感器数据。系统将以指定的频率向用户上报传感器数据。 订阅加速度传感器，需要申请ohos.permission.ACCELEROMETER权限； 订阅陀螺仪传感器，需要申请ohos.permission.GYROSCOPE权限； 订阅计步器相关传感器时，需要申请ohos.permission.ACTIVITY_MOTION权限； 订阅与健康相关的传感器时，比如心率传感器，需要申请ohos.permission.READ_HEALTH_DATA权限，否则订阅失败。 订阅其余传感器不需要申请权限。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| id | 指向传感器订阅ID的指针。请参考 [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid)。 |
| attribute | 指向订阅属性的指针，该属性用于指定数据报告频率。请参考 [Sensor_SubscriptionAttribute](_sensor.md#sensor_subscriptionattribute)。 |
| subscriber | 指向订阅者信息的指针，该信息用于指定的回调函数报告传感器数据。请参考 [Sensor_Subscriber](_sensor.md#sensor_subscriber)。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**Permission**:

ohos.permission.ACCELEROMETER or ohos.permission.GYROSCOPE or ohos.permission.ACTIVITY_MOTION or ohos.permission.READ_HEALTH_DATA

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"
4. #include <thread>

6. const int SENSOR_LOG_DOMAIN = 0xD002700;
7. const char *TAG = "[Sensor]";
8. constexpr Sensor_Type SENSOR_ID { SENSOR_TYPE_ACCELEROMETER };
9. constexpr uint32_t SENSOR_NAME_LENGTH_MAX = 64;
10. constexpr int64_t SENSOR_SAMPLE_PERIOD = 200000000;
11. constexpr int32_t SLEEP_TIME_MS = 1000;
12. constexpr int64_t INVALID_VALUE = -1;
13. constexpr float INVALID_RESOLUTION = -1.0F;
14. Sensor_Subscriber *g_user = nullptr;

16. // 定义回调函数
17. void SensorDataCallbackImpl(Sensor_Event *event) {
18. if (event == nullptr) {
19. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "event is null");
20. return;
21. }
22. int64_t timestamp = INVALID_VALUE;
23. // 获取传感器数据的时间戳。
24. int32_t ret = OH_SensorEvent_GetTimestamp(event, &timestamp);
25. if (ret != SENSOR_SUCCESS) {
26. return;
27. }
28. Sensor_Type sensorType;
29. // 获取传感器类型。
30. ret = OH_SensorEvent_GetType(event, &sensorType);
31. if (ret != SENSOR_SUCCESS) {
32. return;
33. }
34. Sensor_Accuracy accuracy = SENSOR_ACCURACY_UNRELIABLE;
35. // 获取传感器数据的精度。
36. ret = OH_SensorEvent_GetAccuracy(event, &accuracy);
37. if (ret != SENSOR_SUCCESS) {
38. return;
39. }
40. float *data = nullptr;
41. uint32_t length = 0;
42. // 获取传感器数据。
43. ret = OH_SensorEvent_GetData(event, &data, &length);
44. if (ret != SENSOR_SUCCESS) {
45. return;
46. }
47. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "sensorType:%{public}d, dataLen:%{public}d, accuracy:%{public}d", sensorType, length, accuracy);
48. for (uint32_t i = 0; i < length; ++i) {
49. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "accData[%{public}d]:%{public}f", i, data[i]);
50. }
51. }

53. static napi_value Subscribe(napi_env env, napi_callback_info info) {
54. // 创建Sensor_Subscriber实例。
55. g_user = OH_Sensor_CreateSubscriber();
56. // 设置回调函数来报告传感器数据。
57. int32_t ret = OH_SensorSubscriber_SetCallback(g_user, SensorDataCallbackImpl);
58. if (ret != SENSOR_SUCCESS) {
59. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriber_SetCallback failed");
60. return nullptr;
61. }
62. // 创建Sensor_SubscriptionId实例。
63. Sensor_SubscriptionId *id = OH_Sensor_CreateSubscriptionId();
64. // 设置传感器类型,示例中设置的是SENSOR_TYPE_ACCELEROMETER类型，需开通ohos.permission.ACCELEROMETER权限
65. // 参考传感器开发指导中 开发步骤第2点配置加速度传感器权限。
66. ret = OH_SensorSubscriptionId_SetType(id, SENSOR_ID);
67. if (ret != SENSOR_SUCCESS) {
68. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionId_SetType failed");
69. return nullptr;
70. }
71. // 创建Sensor_SubscriptionAttribute实例。
72. Sensor_SubscriptionAttribute *attr = OH_Sensor_CreateSubscriptionAttribute();
73. // 设置传感器数据报告间隔。
74. ret = OH_SensorSubscriptionAttribute_SetSamplingInterval(attr, SENSOR_SAMPLE_PERIOD);
75. if (ret != SENSOR_SUCCESS) {
76. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionAttribute_SetSamplingInterval failed");
77. return nullptr;
78. }
79. // 订阅传感器数据。
80. ret = OH_Sensor_Subscribe(id, attr, g_user);
81. if (ret != SENSOR_SUCCESS) {
82. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Subscribe failed");
83. return nullptr;
84. }
85. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Subscribe successful");
86. std::this_thread::sleep_for(std::chrono::milliseconds(SLEEP_TIME_MS));
87. // 取消订阅传感器数据。
88. ret = OH_Sensor_Unsubscribe(id, g_user);
89. if (ret != SENSOR_SUCCESS) {
90. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Unsubscribe failed");
91. return nullptr;
92. }
93. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Unsubscribe successful");
94. if (id != nullptr) {
95. // 销毁Sensor_SubscriptionId实例。
96. OH_Sensor_DestroySubscriptionId(id);
97. }
98. if (attr != nullptr) {
99. // 销毁Sensor_SubscriptionAttribute实例。
100. OH_Sensor_DestroySubscriptionAttribute(attr);
101. }
102. if (g_user != nullptr) {
103. // 销毁Sensor_Subscriber实例并回收内存。
104. OH_Sensor_DestroySubscriber(g_user);
105. g_user = nullptr;
106. }
107. return nullptr;
108. }
```

### OH_Sensor_Unsubscribe()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Sensor_Result OH_Sensor_Unsubscribe(const Sensor_SubscriptionId *id, const Sensor_Subscriber *subscriber)
```

**描述**：

取消订阅传感器数据。 取消订阅加速度计传感器，需要申请ohos.permission.ACCELEROMETER权限； 取消订阅陀螺仪传感器，需要申请ohos.permission.GYROSCOPE权限； 取消订阅计步器相关传感器时，需要申请ohos.permission.ACTIVITY_MOTION权限； 取消订阅与健康相关的传感器时，需要申请ohos.permission.READ_HEALTH_DATA权限，否则取消订阅失败。 取消订阅其余传感器不需要申请权限。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| id | 指向传感器订阅ID的指针。请参考 [Sensor_SubscriptionId](_sensor.md#sensor_subscriptionid)。 |
| subscriber | 指向订阅者信息的指针，该信息用于指定的回调函数报告传感器数据。请参考 [Sensor_Subscriber](_sensor.md#sensor_subscriber)。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**Permission**:

ohos.permission.ACCELEROMETER or ohos.permission.GYROSCOPE or ohos.permission.ACTIVITY_MOTION or ohos.permission.READ_HEALTH_DATA

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"
4. #include <thread>

6. const int SENSOR_LOG_DOMAIN = 0xD002700;
7. const char *TAG = "[Sensor]";
8. constexpr Sensor_Type SENSOR_ID { SENSOR_TYPE_ACCELEROMETER };
9. constexpr uint32_t SENSOR_NAME_LENGTH_MAX = 64;
10. constexpr int64_t SENSOR_SAMPLE_PERIOD = 200000000;
11. constexpr int32_t SLEEP_TIME_MS = 1000;
12. constexpr int64_t INVALID_VALUE = -1;
13. constexpr float INVALID_RESOLUTION = -1.0F;
14. Sensor_Subscriber *g_user = nullptr;

16. // 定义回调函数
17. void SensorDataCallbackImpl(Sensor_Event *event) {
18. if (event == nullptr) {
19. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "event is null");
20. return;
21. }
22. int64_t timestamp = INVALID_VALUE;
23. // 获取传感器数据的时间戳。
24. int32_t ret = OH_SensorEvent_GetTimestamp(event, &timestamp);
25. if (ret != SENSOR_SUCCESS) {
26. return;
27. }
28. Sensor_Type sensorType;
29. // 获取传感器类型。
30. ret = OH_SensorEvent_GetType(event, &sensorType);
31. if (ret != SENSOR_SUCCESS) {
32. return;
33. }
34. Sensor_Accuracy accuracy = SENSOR_ACCURACY_UNRELIABLE;
35. // 获取传感器数据的精度。
36. ret = OH_SensorEvent_GetAccuracy(event, &accuracy);
37. if (ret != SENSOR_SUCCESS) {
38. return;
39. }
40. float *data = nullptr;
41. uint32_t length = 0;
42. // 获取传感器数据。
43. ret = OH_SensorEvent_GetData(event, &data, &length);
44. if (ret != SENSOR_SUCCESS) {
45. return;
46. }
47. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "sensorType:%{public}d, dataLen:%{public}d, accuracy:%{public}d", sensorType, length, accuracy);
48. for (uint32_t i = 0; i < length; ++i) {
49. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "accData[%{public}d]:%{public}f", i, data[i]);
50. }
51. }

53. static napi_value Unsubscribe(napi_env env, napi_callback_info info) {
54. // 创建Sensor_Subscriber实例。
55. g_user = OH_Sensor_CreateSubscriber();
56. // 设置回调函数来报告传感器数据。
57. int32_t ret = OH_SensorSubscriber_SetCallback(g_user, SensorDataCallbackImpl);
58. if (ret != SENSOR_SUCCESS) {
59. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriber_SetCallback failed");
60. return nullptr;
61. }
62. // 创建Sensor_SubscriptionId实例。
63. Sensor_SubscriptionId *id = OH_Sensor_CreateSubscriptionId();
64. // 设置传感器类型,示例中设置的是SENSOR_TYPE_ACCELEROMETER类型，需开通ohos.permission.ACCELEROMETER权限
65. // 参考传感器开发指导中 开发步骤第2点配置加速度传感器权限。
66. ret = OH_SensorSubscriptionId_SetType(id, SENSOR_ID);
67. if (ret != SENSOR_SUCCESS) {
68. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionId_SetType failed");
69. return nullptr;
70. }
71. // 创建Sensor_SubscriptionAttribute实例。
72. Sensor_SubscriptionAttribute *attr = OH_Sensor_CreateSubscriptionAttribute();
73. // 设置传感器数据报告间隔。
74. ret = OH_SensorSubscriptionAttribute_SetSamplingInterval(attr, SENSOR_SAMPLE_PERIOD);
75. if (ret != SENSOR_SUCCESS) {
76. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionAttribute_SetSamplingInterval failed");
77. return nullptr;
78. }
79. // 订阅传感器数据。
80. ret = OH_Sensor_Subscribe(id, attr, g_user);
81. if (ret != SENSOR_SUCCESS) {
82. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Subscribe failed");
83. return nullptr;
84. }
85. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Subscribe successful");
86. std::this_thread::sleep_for(std::chrono::milliseconds(SLEEP_TIME_MS));
87. // 取消订阅传感器数据。
88. ret = OH_Sensor_Unsubscribe(id, g_user);
89. if (ret != SENSOR_SUCCESS) {
90. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Unsubscribe failed");
91. return nullptr;
92. }
93. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Unsubscribe successful");
94. if (id != nullptr) {
95. // 销毁Sensor_SubscriptionId实例。
96. OH_Sensor_DestroySubscriptionId(id);
97. }
98. if (attr != nullptr) {
99. // 销毁Sensor_SubscriptionAttribute实例。
100. OH_Sensor_DestroySubscriptionAttribute(attr);
101. }
102. if (g_user != nullptr) {
103. // 销毁Sensor_Subscriber实例并回收内存。
104. OH_Sensor_DestroySubscriber(g_user);
105. g_user = nullptr;
106. }
107. return nullptr;
108. }
```

### OH_SensorEvent_GetAccuracy()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_SensorEvent_GetAccuracy(Sensor_Event* sensorEvent, Sensor_Accuracy *accuracy)
```

**描述**：

获取传感器数据的精度。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensorEvent | 指向传感器数据信息的指针。 |
| accuracy | 指向精度的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorEvent_GetData()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorEvent_GetData(Sensor_Event* sensorEvent, float **data, uint32_t *length)
```

**描述**：

获取传感器数据。数据的长度和内容依赖于监听的传感器类型，传感器上报的数据格式如下：

SENSOR_TYPE_ACCELEROMETER:data[0]、data[1]、data[2]分别表示设备x、y、z轴的加速度分量，单位m/s²；

SENSOR_TYPE_GYROSCOPE:data[0]、data[1]、data[2]分别表示设备x、y、z轴的旋转角速度，单位弧度/s；

SENSOR_TYPE_AMBIENT_LIGHT:data[0]表示环境光强度，单位lux；

SENSOR_TYPE_MAGNETIC_FIELD:data[0]、data[1]、data[2]分别表示设备x、y、z轴的地磁分量，单位微特斯拉；

SENSOR_TYPE_BAROMETER:data[0]表示气压值，单位hPa；

SENSOR_TYPE_HALL:data[0]表示皮套吸合状态，0表示打开，大于0表示吸附；

SENSOR_TYPE_PROXIMITY:data[0]表示接近状态，0表示接近，大于0表示远离；

SENSOR_TYPE_ORIENTATION:data[0]、data[1]、data[2]分别表示设备绕z、x、y轴的角度，单位度；

SENSOR_TYPE_GRAVITY:data[0]、data[1]、data[2]分别表示设备x、y、z轴的重力加速度分量，单位m/s²；

SENSOR_TYPE_ROTATION_VECTOR:data[0]、data[1]、data[2]分别表示设备x、y、z轴的旋转角度，单位度，data[3]表示旋转向量元素；

SENSOR_TYPE_PEDOMETER_DETECTION:data[0]表示计步检测状态，1表示检测到了步数变化；

SENSOR_TYPE_PEDOMETER:data[0]表示步数；

SENSOR_TYPE_HEART_RATE:data[0]表示心率数值；

SENSOR_TYPE_LINEAR_ACCELERATION:从API Version 13开始支持，data[0]、data[1]、data[2]分别表示绕设备的x、y、z的线性加速度，单位m/s²；

SENSOR_TYPE_GAME_ROTATION_VECTOR:从API Version 13开始支持，data[0]、data[1]、data[2]分别表示设备分别围绕x、y、z的旋转角度，单位为度，data[3]表示旋转向量。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensorEvent | 传感器数据信息。 |
| data | 出参，传感器数据。 |
| length | 出参，数组长度。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"
4. #include <thread>

6. const int SENSOR_LOG_DOMAIN = 0xD002700;
7. const char *TAG = "[Sensor]";
8. constexpr Sensor_Type SENSOR_ID { SENSOR_TYPE_ACCELEROMETER };
9. constexpr uint32_t SENSOR_NAME_LENGTH_MAX = 64;
10. constexpr int64_t SENSOR_SAMPLE_PERIOD = 200000000;
11. constexpr int32_t SLEEP_TIME_MS = 1000;
12. constexpr int64_t INVALID_VALUE = -1;
13. constexpr float INVALID_RESOLUTION = -1.0F;
14. Sensor_Subscriber *g_user = nullptr;

16. // 定义回调函数
17. void SensorDataCallbackImpl(Sensor_Event *event) {
18. if (event == nullptr) {
19. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "event is null");
20. return;
21. }
22. int64_t timestamp = INVALID_VALUE;
23. // 获取传感器数据的时间戳。
24. int32_t ret = OH_SensorEvent_GetTimestamp(event, &timestamp);
25. if (ret != SENSOR_SUCCESS) {
26. return;
27. }
28. Sensor_Type sensorType;
29. // 获取传感器类型。
30. ret = OH_SensorEvent_GetType(event, &sensorType);
31. if (ret != SENSOR_SUCCESS) {
32. return;
33. }
34. Sensor_Accuracy accuracy = SENSOR_ACCURACY_UNRELIABLE;
35. // 获取传感器数据的精度。
36. ret = OH_SensorEvent_GetAccuracy(event, &accuracy);
37. if (ret != SENSOR_SUCCESS) {
38. return;
39. }
40. float *data = nullptr;
41. uint32_t length = 0;
42. // 获取传感器数据。
43. ret = OH_SensorEvent_GetData(event, &data, &length);
44. if (ret != SENSOR_SUCCESS) {
45. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorEvent_GetData failed");
46. return;
47. }
48. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorEvent_GetData successful");
49. for (uint32_t i = 0; i < length; ++i) {
50. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "accData[%{public}d]:%{public}f", i, data[i]);
51. }
52. }

54. static napi_value SensorEventGetData(napi_env env, napi_callback_info info) {
55. // 创建Sensor_Subscriber实例。
56. g_user = OH_Sensor_CreateSubscriber();
57. // 设置回调函数来报告传感器数据。
58. int32_t ret = OH_SensorSubscriber_SetCallback(g_user, SensorDataCallbackImpl);
59. if (ret != SENSOR_SUCCESS) {
60. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriber_SetCallback failed");
61. return nullptr;
62. }
63. // 创建Sensor_SubscriptionId实例。
64. Sensor_SubscriptionId *id = OH_Sensor_CreateSubscriptionId();
65. // 设置传感器类型,示例中设置的是SENSOR_TYPE_ACCELEROMETER类型，需开通ohos.permission.ACCELEROMETER权限
66. // 参考传感器开发指导中 开发步骤第2点配置加速度传感器权限。
67. ret = OH_SensorSubscriptionId_SetType(id, SENSOR_ID);
68. if (ret != SENSOR_SUCCESS) {
69. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionId_SetType failed");
70. return nullptr;
71. }
72. // 创建Sensor_SubscriptionAttribute实例。
73. Sensor_SubscriptionAttribute *attr = OH_Sensor_CreateSubscriptionAttribute();
74. // 设置传感器数据报告间隔。
75. ret = OH_SensorSubscriptionAttribute_SetSamplingInterval(attr, SENSOR_SAMPLE_PERIOD);
76. if (ret != SENSOR_SUCCESS) {
77. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionAttribute_SetSamplingInterval failed");
78. return nullptr;
79. }
80. // 订阅传感器数据。
81. ret = OH_Sensor_Subscribe(id, attr, g_user);
82. if (ret != SENSOR_SUCCESS) {
83. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Subscribe failed");
84. return nullptr;
85. }
86. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Subscribe successful");
87. std::this_thread::sleep_for(std::chrono::milliseconds(SLEEP_TIME_MS));
88. // 取消订阅传感器数据。
89. ret = OH_Sensor_Unsubscribe(id, g_user);
90. if (ret != SENSOR_SUCCESS) {
91. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Unsubscribe failed");
92. return nullptr;
93. }
94. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_Sensor_Unsubscribe successful");
95. if (id != nullptr) {
96. // 销毁Sensor_SubscriptionId实例。
97. OH_Sensor_DestroySubscriptionId(id);
98. }
99. if (attr != nullptr) {
100. // 销毁Sensor_SubscriptionAttribute实例。
101. OH_Sensor_DestroySubscriptionAttribute(attr);
102. }
103. if (g_user != nullptr) {
104. // 销毁Sensor_Subscriber实例并回收内存。
105. OH_Sensor_DestroySubscriber(g_user);
106. g_user = nullptr;
107. }
108. return nullptr;
109. }
```

### OH_SensorEvent_GetTimestamp()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorEvent_GetTimestamp(Sensor_Event* sensorEvent, int64_t *timestamp)
```

**描述**：

获取传感器数据的时间戳。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensorEvent | 指向传感器数据信息的指针。 |
| timestamp | 时间戳指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorEvent_GetType()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_SensorEvent_GetType(Sensor_Event* sensorEvent, Sensor_Type *sensorType)
```

**描述**：

获取传感器类型。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensorEvent | 指向传感器数据信息的指针。 |
| sensorType | 指向传感器类型的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorInfo_GetMaxSamplingInterval()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorInfo_GetMaxSamplingInterval(Sensor_Info* sensor, int64_t *maxSamplingInterval)
```

**描述**：

获取传感器的最大数据上报间隔时间。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensor | 指向传感器信息的指针。 |
| maxSamplingInterval | 指向最大数据报告间隔的指针，单位为纳秒。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorInfo_GetMinSamplingInterval()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorInfo_GetMinSamplingInterval(Sensor_Info* sensor, int64_t *minSamplingInterval)
```

**描述**：

获取传感器的最小数据上报间隔。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensor | 指向传感器信息的指针。 |
| minSamplingInterval | 指向最小数据报告间隔的指针，以纳秒为单位。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorInfo_GetName()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorInfo_GetName (Sensor_Info* sensor, char *sensorName, uint32_t *length)
```

**描述**：

获取传感器名称。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensor | 指向传感器信息的指针。 |
| sensorName | 指向传感器名称的指针。 |
| length | 指向长度的指针，以字节为单位。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorInfo_GetResolution()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorInfo_GetResolution(Sensor_Info* sensor, float *resolution)
```

**描述**：

获取传感器分辨率。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensor | 指向传感器信息的指针。 |
| resolution | 指向传感器分辨率的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorInfo_GetType()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_SensorInfo_GetType(Sensor_Info* sensor, Sensor_Type *sensorType)
```

**描述**：

获取传感器类型。

**起始版本**： 11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensor | 指向传感器信息的指针。 |
| sensorType | 指向传感器类型的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorInfo_GetVendorName()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorInfo_GetVendorName(Sensor_Info* sensor, char *vendorName, uint32_t *length)
```

**描述**：

获取传感器的厂商名称。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| sensor | 指向传感器信息的指针。 |
| vendorName | 指向供应商名称的指针。 |
| length | 指向长度的指针，以字节为单位。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorSubscriber_GetCallback()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_SensorSubscriber_GetCallback(Sensor_Subscriber* subscriber, Sensor_EventCallback *callback)
```

**描述**：

获取用于上报传感器数据的回调函数。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| subscriber | 指向传感器订阅者信息的指针。 |
| callback | 指向回调函数的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorSubscriber_SetCallback()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorSubscriber_SetCallback (Sensor_Subscriber* subscriber, const Sensor_EventCallback callback )
```

**描述**：

设置一个回调函数来上报传感器数据。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| subscriber | 指向传感器订阅者信息的指针。 |
| callback | 设置回调函数。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";
7. constexpr int64_t INVALID_VALUE = -1;

9. void SensorDataCallbackImpl(Sensor_Event *event) {
10. if (event == nullptr) {
11. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "event is null");
12. return;
13. }
14. int64_t timestamp = INVALID_VALUE;
15. // 获取传感器数据的时间戳。
16. int32_t ret = OH_SensorEvent_GetTimestamp(event, &timestamp);
17. if (ret != SENSOR_SUCCESS) {
18. return;
19. }
20. Sensor_Type sensorType;
21. // 获取传感器类型。
22. ret = OH_SensorEvent_GetType(event, &sensorType);
23. if (ret != SENSOR_SUCCESS) {
24. return;
25. }
26. Sensor_Accuracy accuracy = SENSOR_ACCURACY_UNRELIABLE;
27. // 获取传感器数据的精度。
28. ret = OH_SensorEvent_GetAccuracy(event, &accuracy);
29. if (ret != SENSOR_SUCCESS) {
30. return;
31. }
32. float *data = nullptr;
33. uint32_t length = 0;
34. // 获取传感器数据。
35. ret = OH_SensorEvent_GetData(event, &data, &length);
36. if (ret != SENSOR_SUCCESS) {
37. return;
38. }
39. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "sensorType:%{public}d, dataLen:%{public}d, accuracy:%{public}d", sensorType, length, accuracy);
40. for (uint32_t i = 0; i < length; ++i) {
41. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "data[%{public}d]:%{public}f", i, data[i]);
42. }
43. }

45. static napi_value SensorSubscriberSetCallback(napi_env env, napi_callback_info info) {
46. // 创建Sensor_Subscriber实例。
47. Sensor_Subscriber *subscriberTemp = OH_Sensor_CreateSubscriber();
48. int32_t ret = OH_SensorSubscriber_SetCallback(subscriberTemp, SensorDataCallbackImpl);
49. if (ret != SENSOR_SUCCESS) {
50. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriber_SetCallback failed");
51. } else {
52. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriber_SetCallback successful");
53. }
54. // 销毁Sensor_Subscriber实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁
55. if (subscriberTemp != nullptr) {
56. OH_Sensor_DestroySubscriber(subscriberTemp);
57. }
58. napi_value result;
59. napi_create_int32(env, ret, &result);
60. return result;
61. }
```

### OH_SensorSubscriptionAttribute_GetSamplingInterval()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorSubscriptionAttribute_GetSamplingInterval (Sensor_SubscriptionAttribute * attribute, int64_t * samplingInterval )
```

**描述**：

获取传感器数据上报间隔。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| attribute | 指向传感器订阅属性的指针。 |
| samplingInterval | 指向数据报告间隔的指针，以纳秒为单位。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorSubscriptionAttribute_SetSamplingInterval()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorSubscriptionAttribute_SetSamplingInterval(Sensor_SubscriptionAttribute* attribute, const int64_t samplingInterval)
```

**描述**：

设置传感器数据上报间隔。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| attribute | 指向传感器订阅属性的指针。 |
| samplingInterval | 要设置的数据报告间隔，以纳秒为单位。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";

8. static napi_value SensorSubscriptionAttributeSetSamplingInterval(napi_env env, napi_callback_info info) {
9. // 创建Sensor_SubscriptionAttribute实例。
10. Sensor_SubscriptionAttribute *attr = OH_Sensor_CreateSubscriptionAttribute();
11. int64_t sensorSamplePeriod = 200000000;
12. int32_t ret = OH_SensorSubscriptionAttribute_SetSamplingInterval(attr, sensorSamplePeriod);
13. if (ret != SENSOR_SUCCESS) {
14. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionAttribute_SetSamplingInterval failed");
15. } else {
16. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionAttribute_SetSamplingInterval successful");
17. }
18. // 销毁Sensor_SubscriptionAttribute实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁
19. if (attr != nullptr) {
20. OH_Sensor_DestroySubscriptionAttribute(attr);
21. }
22. napi_value result;
23. napi_create_int32(env, ret, &result);
24. return result;
25. }
```

### OH_SensorSubscriptionId_GetType()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_SensorSubscriptionId_GetType(Sensor_SubscriptionId* id, Sensor_Type *sensorType)
```

**描述**：

获取传感器类型。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| id | 指向传感器订阅ID的指针。 |
| sensorType | 指向传感器类型的指针。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

### OH_SensorSubscriptionId_SetType()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_SensorSubscriptionId_SetType(Sensor_SubscriptionId* id, const Sensor_Type sensorType)
```

**描述**：

设置传感器类型。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| id | 指向传感器订阅ID的指针。 |
| sensorType | 要设置的传感器类型。 |

**返回**：

如果操作成功返回**SENSOR_SUCCESS**；否则返回 [Sensor_Result](_sensor.md#sensor_result) 中定义的错误代码。

**示例**：

详细的开发步骤请参考[传感器开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/sensor-guidelines-capi)。

收起

自动换行

深色代码主题

复制

```c
1. #include "sensors/oh_sensor.h"
2. #include "napi/native_api.h"
3. #include "hilog/log.h"

5. const int SENSOR_LOG_DOMAIN = 0xD002700;
6. const char *TAG = "[Sensor]";

8. static napi_value SensorSubscriptionIdSetType(napi_env env, napi_callback_info info) {
9. // 创建Sensor_SubscriptionId实例。
10. Sensor_SubscriptionId *id = OH_Sensor_CreateSubscriptionId();
11. Sensor_Type sensorId { SENSOR_TYPE_ACCELEROMETER };
12. int32_t ret = OH_SensorSubscriptionId_SetType(id, sensorId);
13. if (ret != SENSOR_SUCCESS) {
14. OH_LOG_Print(LOG_APP, LOG_ERROR, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionId_SetType failed");
15. } else {
16. OH_LOG_Print(LOG_APP, LOG_INFO, SENSOR_LOG_DOMAIN, TAG, "OH_SensorSubscriptionId_SetType successful");
17. }
18. // 销毁Sensor_SubscriptionId实例：在实际应用中，创建的实例会被用于后续操作，在不再使用时销毁
19. if (id != nullptr) {
20. OH_Sensor_DestroySubscriptionId(id);
21. }
22. napi_value result;
23. napi_create_int32(env, ret, &result);
24. return result;
25. }
```
