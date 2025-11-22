---
title: '@ohos.arkui.StateManagement (状态管理)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-statemanagement
generated: '2025-10-18 03:55:52'
---

状态管理模块提供了应用程序的数据存储能力、持久化数据管理能力、UIAbility数据存储能力和应用程序需要的环境状态、工具。

说明

本模块首批接口从API version 12开始支持，后续版本的新增接口，采用上角标单独标记接口的起始版本。

本文中T和S的含义如下：

| 类型 | 说明 |
| --- | --- |
| T | Class，number，boolean，string和这些类型的数组形式。 |
| S | number，boolean，string。 |

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { AppStorageV2, PersistenceV2, UIUtils }
from '@kit.ArkUI';
```

## AppStorageV2

支持设备PhonePC/2in1TabletTVWearable

AppStorageV2具体UI使用说明，详见[AppStorageV2(应用全局的UI状态存储)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-appstoragev2)。

### connect

支持设备PhonePC/2in1TabletTVWearable

static connect<T extends object>(

type: TypeConstructorWithArgs<T>,

keyOrDefaultCreator?: string | StorageDefaultCreator<T>,

defaultCreator?: StorageDefaultCreator<T>

): T | undefined

将键值对数据储存在应用内存中。如果给定的key已经存在于[AppStorageV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-appstoragev2)中，返回对应的值；否则，通过获取默认值的构造器构造默认值，并返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [TypeConstructorWithArgs<T>](js-apis-statemanagement.md#typeconstructorwithargst) | 是 | 指定的类型，若未指定key，则使用type的name作为key。 |
| keyOrDefaultCreator | string | [StorageDefaultCreator<T>](js-apis-statemanagement.md#storagedefaultcreatort) | 否 | 指定的key，或者是获取默认值的构造器。 |
| defaultCreator | StorageDefaultCreator<T> | 否 | 获取默认值的构造器。 |

说明

1、若未指定key，使用第二个参数作为默认构造器；否则使用第三个参数作为默认构造器（第二个参数非法也使用第三个参数作为默认构造器）。

2、确保数据已经存储在AppStorageV2中，可省略默认构造器，获取存储的数据；否则必须指定默认构造器，不指定将导致应用异常。

3、同一个key，connect不同类型的数据会导致应用异常，应用需要确保类型匹配。

4、key建议使用有意义的值，长度不超过255，使用非法字符或空字符的行为是未定义的。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | undefined | 创建或获取AppStorageV2数据成功时，返回数据；否则返回undefined。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { AppStorageV2 } from '@kit.ArkUI';

3. @ObservedV2
4. class SampleClass {
5. @Trace p: number = 0;
6. }

8. // 将key为SampleClass、value为new SampleClass()对象的键值对存储到内存中，并赋值给as1
9. const as1: SampleClass | undefined = AppStorageV2.connect(SampleClass, () => new SampleClass());

11. // 将key为key_as2、value为new SampleClass()对象的键值对存储到内存中，并赋值给as2
12. const as2: SampleClass = AppStorageV2.connect(SampleClass, 'key_as2', () => new SampleClass())!;

14. // key为SampleClass已经在AppStorageV2中，将key为SampleClass的值返回给as3
15. const as3: SampleClass = AppStorageV2.connect(SampleClass) as SampleClass;
```

### remove

支持设备PhonePC/2in1TabletTVWearable

static remove<T>(keyOrType: string | TypeConstructorWithArgs<T>): void

将指定的键值对数据从[AppStorageV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-appstoragev2)里面删除。如果指定的键值不存在于AppStorageV2中，将删除失败。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyOrType | string | TypeConstructorWithArgs<T> | 是 | 需要删除的key；如果指定的是type类型，删除的key为type的name。 |

说明

删除AppStorageV2中不存在的key会报警告。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 假设AppStorageV2中存在key为key_as2的键，从AppStorageV2中删除该键值对数据
2. AppStorageV2.remove('key_as2');

4. // 假设AppStorageV2中存在key为SampleClass的键，从AppStorageV2中删除该键值对数据
5. AppStorageV2.remove(SampleClass);

7. // 假设AppStorageV2中不存在key为key_as1的键，报警告
8. AppStorageV2.remove('key_as1');
```

### keys

支持设备PhonePC/2in1TabletTVWearable

static keys(): Array<string>

获取[AppStorageV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-appstoragev2)中的所有key。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<string> | 所有AppStorageV2中的key。 |

说明

key在Array中的顺序是无序的，与key插入到AppStorageV2中的顺序无关。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 假设AppStorageV2中存在两个key（key_as1、key_as2），返回[key_as1、key_as2]赋值给keys
2. const keys: Array<string> = AppStorageV2.keys();
```

## PersistenceV2

支持设备PhonePC/2in1TabletTVWearable

继承自[AppStorageV2](js-apis-statemanagement.md#appstoragev2)，PersistenceV2具体UI使用说明，详见[PersistenceV2(持久化存储UI状态)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-persistencev2)。

### globalConnect18+

支持设备PhonePC/2in1TabletTVWearable

static globalConnect<T extends object>(type: ConnectOptions<T>): T | undefined

将键值对数据储存在应用磁盘中。如果给定的key已经存在于[PersistenceV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-persistencev2)中，返回对应的值；否则，会通过获取默认值的构造器构造默认值，并返回。如果globalConnect的是@ObservedV2对象，该对象@Trace属性的变化，会触发整个关联对象的自动刷新；非@Trace属性变化则不会，如有必要，可调用PersistenceV2.save接口手动存储。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [ConnectOptions<T>](js-apis-statemanagement.md#connectoptions18) | 是 | 传入的connect参数，详细说明见ConnectOptions参数说明。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | undefined | 创建或获取数据成功时，返回数据；否则返回undefined。 |

说明

1、若未指定key，使用第二个参数作为默认构造器；否则使用第三个参数作为默认构造器（第二个参数非法也使用第三个参数作为默认构造器）。

2、确保数据已经存储在PersistenceV2中，可省略默认构造器，获取存储的数据；否则必须指定默认构造器，不指定将导致应用异常。

3、同一个key，globalConnect不同类型的数据会导致应用异常，应用需要确保类型匹配。

4、key建议使用有意义的值，可由字母、数字、下划线组成，长度不超过255，使用非法字符或空字符的行为是未定义的。

5、关联[@Observed](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-observed-and-objectlink)对象时，因为该类型的name属性未定义，需要指定key或者自定义name属性。

6、数据的存储路径为应用级别，不同module使用相同的key和相同的加密分区进行globalConnect，存储的数据副本应用仅有一份。

7、globalConnect使用同一个key但设置了不同的加密级别，数据为第一个使用globalConnect的加密级别，并且PersistenceV2中的数据也会存入最先使用key的加密级别。

8、connect和globalConnect不建议混用，因为数据副本路径不同，如果混用，则key不可以一样，否则会crash。

9、EL5加密要想生效，需要开发者在module.json中配置字段ohos.permission.PROTECT_SCREEN_LOCK_DATA，使用说明见[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)。

**示例：**

仅供开发者了解globalConnect用法，完整使用需开发者自己写出@Entry组件。

收起

自动换行

深色代码主题

复制

```typescript
1. import { PersistenceV2, Type, ConnectOptions } from '@kit.ArkUI';
2. import { contextConstant } from '@kit.AbilityKit';

4. @ObservedV2
5. class SampleChild {
6. @Trace childId: number = 0;
7. groupId: number = 1;
8. }

10. @ObservedV2
11. export class Sample {
12. // 对于复杂对象需要@Type修饰，确保序列化成功
13. @Type(SampleChild)
14. @Trace father: SampleChild = new SampleChild();
15. }

17. // key不传入尝试用为type的name作为key，加密参数不传入默认加密等级为EL2
18. const p: Sample = PersistenceV2.globalConnect({ type: Sample, defaultCreator: () => new Sample() })!;

20. // 使用key:global1连接，传入加密等级为EL1
21. const p1: Sample = PersistenceV2.globalConnect({
22. type: Sample,
23. key: 'global1',
24. defaultCreator: () => new Sample(),
25. areaMode: contextConstant.AreaMode.EL1
26. })!;

28. // 使用key:global2连接，使用构造函数形式，加密参数不传入默认加密等级为EL2
29. const p2: Sample = PersistenceV2.globalConnect({ type: Sample, key: 'global2', defaultCreator: () => new Sample() })!;

31. // 使用key:global3连接，直接写加密数值，范围只能在0-4，否则运行会crash,例如加密设置为EL3
32. const p3: Sample = PersistenceV2.globalConnect({
33. type: Sample,
34. key: 'global3',
35. defaultCreator: () => new Sample(),
36. areaMode: 3
37. })!;
```

### save

支持设备PhonePC/2in1TabletTVWearable

static save<T>(keyOrType: string | TypeConstructorWithArgs<T>): void

将指定的键值对数据持久化一次。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| keyOrType | string | TypeConstructorWithArgs<T> | 是 | 需要持久化的key；如果指定的是type类型，持久化的key为type的name。 |

说明

由于非[@Trace](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-observedv2-and-trace)的数据改变不会触发[PersistenceV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-persistencev2)的自动持久化，如有必要，可调用该接口持久化对应key的数据。

手动持久化当前内存中不处于connect状态的key是无意义的。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. @ObservedV2
2. class SampleClass {
3. @Trace p: number = 0;
4. }

6. // 假设PersistenceV2中存在key为key_as2的键，持久化该键值对数据
7. PersistenceV2.save('key_as2');

9. // 假设PersistenceV2中存在key为SampleClass的键，持久化该键值对数据
10. PersistenceV2.save(SampleClass);

12. // 假设PersistenceV2中不存在key为key_as1的键，无意义的操作
13. PersistenceV2.save('key_as1');
```

### notifyOnError

支持设备PhonePC/2in1TabletTVWearable

static notifyOnError(callback: PersistenceErrorCallback | undefined): void

在持久化失败时调用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | PersistenceErrorCallback | undefined | 是 | 持久化失败时调用。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 持久化失败时调用
2. PersistenceV2.notifyOnError((key: string, reason: string, msg: string) => {
3. console.error(`error key: ${key}, reason: ${reason}, message: ${msg}`);
4. });
```

## ConnectOptions18+

支持设备PhonePC/2in1TabletTVWearable

globalConnect参数类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | TypeConstructorWithArgs<T> | 否 | 否 | 指定的类型。 |
| key | string | 否 | 是 | 传入的key，不传则使用type的名字作为key。 |
| defaultCreator | StorageDefaultCreator<T> | 否 | 是 | 默认数据的构造器，建议传递，如果globalConnect是第一次连接key，不传会报错。 |
| areaMode | contextConstant.AreaMode | 否 | 是 | 加密级别：EL1-EL5，详见[加密级别](../harmonyos-guides/application-context-stage.md#获取和修改加密分区)，对应数值：0-4，不传时默认为EL2，不同加密级别对应不同的加密分区，即不同的存储路径，传入的加密等级数值不在0-4会直接运行crash。 |

## UIUtils

支持设备PhonePC/2in1TabletTVWearable

UIUtils提供一些方法，用于处理状态管理相关的数据转换。

### getTarget

支持设备PhonePC/2in1TabletTVWearable

static getTarget<T extends object>(source: T): T

从状态管理框架包裹的代理对象中获取原始对象。详见[getTarget接口：获取状态管理框架代理前的原始对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-gettarget)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | T | 是 | 数据源对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 数据源对象去除状态管理框架所加代理后的原始对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIUtils } from '@kit.ArkUI';
2. class NonObservedClass {
3. name: string = 'Tom';
4. }
5. let nonObservedClass: NonObservedClass = new NonObservedClass();
6. @Entry
7. @Component
8. struct Index {
9. @State someClass: NonObservedClass = nonObservedClass;
10. build() {
11. Column() {
12. Text(`this.someClass === nonObservedClass: ${this.someClass === nonObservedClass}`) // false
13. Text(`UIUtils.getTarget(this.someClass) === nonObservedClass: ${UIUtils.getTarget(this.someClass) ===
14. nonObservedClass}`) // true
15. }
16. }
17. }
```

### makeObserved

支持设备PhonePC/2in1TabletTVWearable

static makeObserved<T extends object>(source: T): T

将普通不可观察数据变为可观察数据。详见[makeObserved接口：将非观察数据变为可观察数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-makeobserved)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | T | 是 | 数据源对象。支持非@Observed和@ObservedV2装饰的class，JSON.parse返回的Object和@Sendable修饰的class。  支持Array、Map、Set和Date。  支持collection.Array, collection.Set和collection.Map。  具体使用规则，详见[makeObserved接口：将非观察数据变为可观察数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-makeobserved)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 可观察的数据。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIUtils } from '@kit.ArkUI';
2. class NonObservedClass {
3. name: string = 'Tom';
4. }

6. @Entry
7. @ComponentV2
8. struct Index {
9. observedClass: NonObservedClass = UIUtils.makeObserved(new NonObservedClass());
10. nonObservedClass: NonObservedClass = new NonObservedClass();
11. build() {
12. Column() {
13. Text(`observedClass: ${this.observedClass.name}`)
14. .onClick(() => {
15. this.observedClass.name = 'Jane'; // 刷新
16. })
17. Text(`observedClass: ${this.nonObservedClass.name}`)
18. .onClick(() => {
19. this.nonObservedClass.name = 'Jane'; // 不刷新
20. })
21. }
22. }
23. }
```

### enableV2Compatibility19+

支持设备PhonePC/2in1TabletTVWearable

static enableV2Compatibility<T extends object>(source: T): T

使V1的状态变量能够在@ComponentV2中观察，主要应用于状态管理V1、V2混用场景。详见[状态管理V1V2混用文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-v1-v2-mixusage)。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | T | 是 | 数据源，仅支持V1状态数据。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 如果数据源是V1的状态数据，则返回能够在@ComponentV2中观察的数据。否则返回数据源本身。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIUtils } from '@kit.ArkUI';

3. @Observed
4. class ObservedClass {
5. name: string = 'Tom';
6. }

8. @Entry
9. @Component
10. struct CompV1 {
11. @State observedClass: ObservedClass = new ObservedClass();

13. build() {
14. Column() {
15. Text(`@State observedClass: ${this.observedClass.name}`)
16. .onClick(() => {
17. this.observedClass.name = 'State'; // 刷新
18. })
19. // 将V1的状态变量使能V2的观察能力
20. CompV2({ observedClass: UIUtils.enableV2Compatibility(this.observedClass) })
21. }
22. }
23. }

25. @ComponentV2
26. struct CompV2 {
27. @Param observedClass: ObservedClass = new ObservedClass();

29. build() {
30. // V1状态变量在使能V2观察能力后，可以在V2观察第一层的变化
31. Text(`@Param observedClass: ${this.observedClass.name}`)
32. .onClick(() => {
33. this.observedClass.name = 'Param'; // 刷新
34. })
35. }
36. }
```

### makeV1Observed19+

支持设备PhonePC/2in1TabletTVWearable

static makeV1Observed<T extends object>(source: T): T

将不可观察的对象包装成状态管理V1可观察的对象，其能力等同于@Observed，可初始化@ObjectLink。

该接口可搭配[enableV2Compatibility](js-apis-statemanagement.md#enablev2compatibility19)应用于状态管理V1和V2混用场景，详见[状态管理V1V2混用文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-v1-v2-mixusage)。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | T | 是 | 数据源。支持普通class、Array、Map、Set、Date类型。  不支持[collections类型](arkts-apis-arkts-collections.md)和[@Sendable](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-sendable)修饰的class。  不支持undefined和null。不支持状态管理V2的数据和[makeObserved](js-apis-statemanagement.md#makeobserved)的返回值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 对于支持的入参类型，返回状态管理V1的观察数据。对于不支持的入参类型，返回数据源对象本身。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIUtils } from '@kit.ArkUI';

3. class Outer {
4. outerValue: string = 'outer';
5. inner: Inner;

7. constructor(inner: Inner) {
8. this.inner = inner;
9. }
10. }

12. class Inner {
13. interValue: string = 'inner';
14. }

16. @Entry
17. @Component
18. struct Index {
19. @State outer: Outer = new Outer(UIUtils.makeV1Observed(new Inner()));

21. build() {
22. Column() {
23. // makeV1Observed的返回值可初始化@ObjectLink
24. Child({ inner: this.outer.inner })
25. }
26. .height('100%')
27. .width('100%')
28. }
29. }

31. @Component
32. struct Child {
33. @ObjectLink inner: Inner;

35. build() {
36. Text(`${this.inner.interValue}`)
37. .onClick(() => {
38. this.inner.interValue += '!';
39. })
40. }
41. }
```

### makeBinding20+

支持设备PhonePC/2in1TabletTVWearable

static makeBinding<T>(getter: GetterCallback<T>): Binding<T>

创建只读的单向数据绑定实例，用于构建@Builder函数中参数类型为Binding的对应实参。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| getter | [GetterCallback<T>](js-apis-statemanagement.md#gettercallback20) | 是 | 获取值的回调函数，每次访问值都会重新执行函数，获取最新值。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Binding<T>](js-apis-statemanagement.md#bindingt20) | 仅包含一个value属性，用于获取当前绑定的值。只能读取值，不能直接修改。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Binding, MutableBinding, UIUtils } from '@kit.ArkUI';

3. @Builder
4. function CustomButton(num1: Binding<number>) {
5. Row() {
6. Button(`Custom Button: ${num1.value}`)
7. .onClick(() => {
8. // num1.value += 1; 会报错，Binding类型不支持修改
9. })
10. }
11. }

13. @Entry
14. @ComponentV2
15. struct CompV2 {
16. @Local number1: number = 5;
17. @Local number2: number = 10;

19. build() {
20. Column() {
21. Text('parent component')

23. CustomButton(
24. /**
25. * 创建只读绑定实例
26. * @param getter - 返回this.number1的函数
27. * @returns 只读的Binding<number>对象
28. *
29. * 特点：
30. * 1. 每次访问.value时重新计算
31. * 2. 不能直接修改值
32. */
33. UIUtils.makeBinding<number>(
34. () => this.number1 // GetterCallback
35. )
36. )
37. }
38. }
39. }
```

### makeBinding20+

支持设备PhonePC/2in1TabletTVWearable

static makeBinding<T>(getter: GetterCallback<T>, setter: SetterCallback<T>): MutableBinding<T>

创建可修改的双向数据绑定实例，用于构建@Builder函数中参数类型为MutableBinding的对应实参。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| getter | [GetterCallback<T>](js-apis-statemanagement.md#gettercallback20) | 是 | 获取值的回调函数，每次访问值都会重新执行函数，获取最新值。 |
| setter | [SetterCallback<T>](js-apis-statemanagement.md#settercallback20) | 是 | 定义如何更新值，当.value被修改时自动调用此函数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [MutableBinding<T>](js-apis-statemanagement.md#mutablebindingt20) | 包含一个value属性，支持通过.value读取和修改数据，设置值时会检查类型是否匹配泛型T。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Binding, MutableBinding, UIUtils } from '@kit.ArkUI';

3. @Builder
4. function CustomButton(num2: MutableBinding<number>) {
5. Row() {
6. Button(`Custom Button: ${num2.value}`)
7. .onClick(() => {
8. // MutableBinding类型支持修改
9. num2.value += 1;
10. })
11. }
12. }

14. @Entry
15. @ComponentV2
16. struct CompV2 {
17. @Local number1: number = 5;
18. @Local number2: number = 10;

20. build() {
21. Column() {
22. Text('parent component')

24. CustomButton(
25. /**
26. * 创建可变绑定
27. * @param getter - 返回this.number2的函数
28. * @param setter - 当绑定值修改时调用的回调
29. * @returns 可变的MutableBinding<number>对象
30. *
31. * 特点：
32. * 1. 支持读取和写入操作
33. * 2. 修改.value时会自动调用setter回调
34. */
35. UIUtils.makeBinding<number>(
36. () => this.number2, // GetterCallback
37. (val: number) => {
38. this.number2 = val;
39. }) // SetterCallback
40. )
41. }
42. }
43. }
```

### addMonitor20+

支持设备PhonePC/2in1TabletTVWearable

static addMonitor(target: object, path: string | string[], monitorCallback: MonitorCallback, options?: MonitorOptions): void

给状态管理V2的状态变量动态添加监听方法，详见[addMonitor/clearMonitor](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-addmonitor-clearmonitor)。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| target | object | 是 | 目标对象，仅支持[@ComponentV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-componentv2)和[@ObservedV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-observedv2-and-trace)实例。  对于不支持的类型，会抛出运行时错误，错误码见表格。 |
| path | string | string[] | 是 | 添加监听的变量名路径。可指定一个路径或者传入string数组用于一次性指定多个监听的变量路径。  仅支持string和string数组，对于不支持的类型，会抛出运行时错误，错误码见表格。 |
| monitorCallback | [MonitorCallback](js-apis-statemanagement.md#monitorcallback20) | 是 | 给对应的状态变量注册的监听函数，即path路径对应的状态变量改变时，会回调对应的函数。  对于不支持的类型，会抛出运行时错误，错误码见表格。 |
| options | [MonitorOptions](js-apis-statemanagement.md#monitoroptions20) | 否 | 监听函数的配置项，具体可见[MonitorOptions](js-apis-statemanagement.md#monitoroptions20)。 |

**错误码：**

以下错误码的详细介绍请参见[状态管理错误码](errorcode-statemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 130000 | The target is not a custom component instance or V2 class instance. |
| 130001 | The path is invalid. |
| 130002 | monitorCallback is not a function or an anonymous function. |

**示例：**

下面的示例：

1. 在ObservedClass的构造方法里，添加对name属性的同步监听回调onChange。
2. 点击Text组件，将name改为Jack和Jane，触发两次onChange回调，打印日志如下。

收起

自动换行

深色代码主题

复制

```vbnet
1. ObservedClass property name change from Tom to Jack
2. ObservedClass property name change from Jack to Jane
```

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIUtils } from '@kit.ArkUI';

3. @ObservedV2
4. class ObservedClass {
5. @Trace name: string = 'Tom';

7. onChange(mon: IMonitor) {
8. mon.dirty.forEach((path: string) => {
9. console.info(`ObservedClass property ${path} change from ${mon.value(path)?.before} to ${mon.value(path)?.now}`);
10. });
11. }

13. constructor() {
14. // 给当前ObservedClass的实例this添加对属性name的监听回调this.onChange，且当前监听回调是同步监听
15. UIUtils.addMonitor(this, 'name', this.onChange, { isSynchronous: true });
16. }
17. }

19. @Entry
20. @ComponentV2
21. struct Index {
22. @Local observedClass: ObservedClass = new ObservedClass();

24. build() {
25. Column() {
26. Text(`name: ${this.observedClass.name}`)
27. .fontSize(20)
28. .onClick(() => {
29. this.observedClass.name = 'Jack';
30. this.observedClass.name = 'Jane';
31. })
32. }
33. }
34. }
```

### clearMonitor20+

支持设备PhonePC/2in1TabletTVWearable

static clearMonitor(target: object, path: string | string[], monitorCallback?: MonitorCallback): void

删除通过[addMonitor](js-apis-statemanagement.md#addmonitor20)给状态管理V2的状态变量添加的监听方法，详见[addMonitor/clearMonitor](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-addmonitor-clearmonitor)。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| target | object | 是 | 目标对象，仅支持[@ComponentV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-componentv2)和[@ObservedV2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-observedv2-and-trace)实例。  对于不支持的类型，会抛出运行时错误，错误码见表格。 |
| path | string | string[] | 是 | 删除监听的变量名路径。可指定一个路径或者传入string数组用于一次性指定删除多个状态变量的监听函数。  仅支持string和数组，对于不支持的类型，会抛出运行时错误，错误码见表格。 |
| monitorCallback | [MonitorCallback](js-apis-statemanagement.md#monitorcallback20) | 否 | 指定被删除的监听函数。  当开发者不传此参数时，将删除path对应变量注册的所有监听函数。  对于不支持的类型，会抛出运行时错误，错误码见表格。 |

**错误码：**

以下错误码的详细介绍请参见[状态管理错误码](errorcode-statemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 130000 | The target is not a custom component instance or V2 class instance. |
| 130001 | The path is invalid. |
| 130002 | monitorCallback is not a function or an anonymous function. |

**示例：**

在下面的示例中：

1. 在ObservedClass的构造方法中，添加对age属性的同步监听回调onChange。
2. 点击Text组件，触发age自增，onChange的监听回调函数被触发。打印日志如下。

收起

自动换行

深色代码主题

复制

```vbnet
1. ObservedClass property age change from 10 to 11
```

1. 点击clear monitor，删除age的监听函数onChange。
2. 再次点击Text组件，触发age自增，onChange不会被触发。

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIUtils } from '@kit.ArkUI';

3. @ObservedV2
4. class ObservedClass {
5. @Trace age: number = 10;

7. onChange(mon: IMonitor) {
8. mon.dirty.forEach((path: string) => {
9. console.info(`ObservedClass property ${path} change from ${mon.value(path)?.before} to ${mon.value(path)?.now}`);
10. });
11. }

13. constructor() {
14. // 给当前ObservedClass的实例this添加对属性name的监听回调this.onChange，且当前监听回调是同步监听
15. UIUtils.addMonitor(this, 'age', this.onChange);
16. }
17. }

19. @Entry
20. @ComponentV2
21. struct Index {
22. @Local observedClass: ObservedClass = new ObservedClass();

24. build() {
25. Column() {
26. Text(`age: ${this.observedClass.age}`)
27. .fontSize(20)
28. .onClick(() => {
29. // 点击触发age++，触发onChange回调
30. this.observedClass.age++;
31. })
32. Button('clear monitor')
33. .onClick(() => {
34. // 点击clearMonitor，删除this.observedClass中age的监听函数onChange
35. // 再次点击触发age++，没有触发监听函数onChange
36. UIUtils.clearMonitor(this.observedClass, 'age', this.observedClass.onChange);
37. })
38. }
39. }
40. }
```

## MonitorOptions20+

支持设备PhonePC/2in1TabletTVWearable

[addMonitor](js-apis-statemanagement.md#addmonitor20)的可选参数，用于配置回调类型。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| isSynchronous | boolean | 否 | 是 | 配置当前回调函数否是为同步回调。true为同步回调。默认值为false，即异步回调。 |

## MonitorCallback20+

支持设备PhonePC/2in1TabletTVWearable

type MonitorCallback = (monitorValue: IMonitor) => void

参数为[IMonitor](ts-state-management-watch-monitor.md#imonitor12)类型的监听回调函数。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| monitorValue | IMonitor | 是 | 回调函数传入的变化信息。 |

## StorageDefaultCreator<T>

支持设备PhonePC/2in1TabletTVWearable

type StorageDefaultCreator<T> = () => T

返回默认构造器的函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 默认构造器执行得到的返回值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PersistenceV2 } from '@kit.ArkUI';

3. @ObservedV2
4. class SampleClass {
5. @Trace id: number = 0;
6. count: number = 1;
7. }

9. @ObservedV2
10. class FatherSampleClass {
11. @Trace sampleClass: SampleClass = new SampleClass();
12. }

14. // 将key为SampleClass、value为new SampleClass()对象的键值对持久化，并赋值给source
15. // StorageDefaultCreator 指的是 () => new FatherSampleClass()
16. const source: FatherSampleClass | undefined = PersistenceV2.connect(FatherSampleClass, () => new FatherSampleClass());

18. @Entry
19. @Component
20. struct SampleComp {
21. data: FatherSampleClass | undefined = source;

23. build() {
24. Column() {
25. Text(`${this.data?.sampleClass.id}`)
26. }
27. }
28. }
```

## TypeConstructorWithArgs<T>

支持设备PhonePC/2in1TabletTVWearable

含有任意入参的类构造器。

### new

支持设备PhonePC/2in1TabletTVWearable

new(...args: any): T

创建并返回一个指定类型T的实例。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| ...args | any | 否 | 函数入参。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | T类型的实例。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PersistenceV2 } from '@kit.ArkUI';

3. @ObservedV2
4. // TypeConstructorWithArgs 指的是 SampleClass
5. class SampleClass {
6. @Trace id: number = 0;
7. count: number = 1;
8. }

10. @ObservedV2
11. class FatherSampleClass {
12. @Trace sampleClass: SampleClass = new SampleClass();
13. }

15. // 将key为SampleClass、value为new SampleClass()对象的键值对持久化，并赋值给source
16. const source: FatherSampleClass | undefined = PersistenceV2.connect(FatherSampleClass, () => new FatherSampleClass());

18. @Entry
19. @Component
20. struct SampleComp {
21. data: FatherSampleClass | undefined = source;

23. build() {
24. Column() {
25. Text(`${this.data?.sampleClass.id}`)
26. }
27. }
28. }
```

## PersistenceErrorCallback

支持设备PhonePC/2in1TabletTVWearable

type PersistenceErrorCallback = (key: string, reason: 'quota' | 'serialization' | 'unknown', message: string) => void

持久化失败时返回错误原因的回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | string | 是 | 出错的键值。 |
| reason | 'quota' | 'serialization' | 'unknown' | 是 | 出错的原因类型。 |
| message | string | 是 | 出错的更多消息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PersistenceV2, Type } from '@kit.ArkUI';

3. @ObservedV2
4. class SampleChild {
5. @Trace id: number = 0;
6. count: number = 10;
7. }

9. @ObservedV2
10. export class Sample {
11. // 对于复杂对象需要@Type修饰，确保序列化成功
12. @Type(SampleChild)
13. @Trace sampleChild: SampleChild = new SampleChild();
14. }

16. // 接受序列化失败的回调
17. // PersistenceErrorCallback 指的是 (key: string, reason: string, msg: string) => {console.error(`error key: ${key}, reason: ${reason}, message: ${msg}`);}
18. PersistenceV2.notifyOnError((key: string, reason: string, msg: string) => {
19. console.error(`error key: ${key}, reason: ${reason}, message: ${msg}`);
20. });

22. @Entry
23. @ComponentV2
24. struct Index {
25. // 在PersistenceV2中创建一个key为Sample的键值对（如果存在，则返回PersistenceV2中的数据），并且和data关联
26. // 对于需要换connect对象的data属性，需要加@Local修饰（不建议对属性换connect的对象）
27. @Local data: Sample = PersistenceV2.connect(Sample, () => new Sample())!;
28. pageStack: NavPathStack = new NavPathStack();

30. build() {
31. Text(`Index add 1 to data.id: ${this.data.sampleChild.id}`)
32. .fontSize(30)
33. .onClick(() => {
34. this.data.sampleChild.id++;
35. })
36. }
37. }
```

## TypeConstructor<T>

支持设备PhonePC/2in1TabletTVWearable

类构造函数。

### new

支持设备PhonePC/2in1TabletTVWearable

new(): T

创建并返回一个指定类型T的实例。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | T类型的实例。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PersistenceV2, Type } from '@kit.ArkUI';

3. @ObservedV2
4. class SampleChild {
5. @Trace id: number = 0;
6. count: number = 10;
7. }

9. @ObservedV2
10. export class Sample {
11. // 对于复杂对象需要@Type修饰，确保序列化成功
12. // TypeConstructor 指的是 SampleChild
13. @Type(SampleChild)
14. @Trace sampleChild: SampleChild = new SampleChild();
15. }

17. @Entry
18. @ComponentV2
19. struct Index {
20. data: Sample = PersistenceV2.connect(Sample, () => new Sample())!;

22. build() {
23. Column() {
24. Text(`Index add 1 to data.id: ${this.data.sampleChild.id}`)
25. .fontSize(30)
26. .onClick(() => {
27. this.data.sampleChild.id++;
28. })
29. }
30. }
31. }
```

## TypeDecorator

支持设备PhonePC/2in1TabletTVWearable

type TypeDecorator = <T>(type: TypeConstructor<T>) => PropertyDecorator

属性装饰器。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [TypeConstructor<T>](js-apis-statemanagement.md#typeconstructort) | 是 | 标记类属性的类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| PropertyDecorator | 属性装饰器。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { PersistenceV2, Type } from '@kit.ArkUI';

3. @ObservedV2
4. class SampleChild {
5. @Trace id: number = 0;
6. count: number = 10;
7. }

9. @ObservedV2
10. export class Sample {
11. // 对于复杂对象需要@Type修饰，确保序列化成功
12. // TypeDecorator 指的是 @Type
13. @Type(SampleChild)
14. @Trace sampleChild: SampleChild = new SampleChild();
15. }

17. @Entry
18. @ComponentV2
19. struct Index {
20. data: Sample = PersistenceV2.connect(Sample, () => new Sample())!;

22. build() {
23. Column() {
24. Text(`Index add 1 to data.id: ${this.data.sampleChild.id}`)
25. .fontSize(30)
26. .onClick(() => {
27. this.data.sampleChild.id++;
28. })
29. }
30. }
31. }
```

## GetterCallback20+

支持设备PhonePC/2in1TabletTVWearable

type GetterCallback<T> = () => T

获取值的回调方法。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | T类型的值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Binding, MutableBinding, UIUtils } from '@kit.ArkUI';

3. @Builder
4. function CustomButton(num1: Binding<number>) {
5. Row() {
6. Button(`Custom Button: ${num1.value}`)
7. .onClick(() => {
8. // num1.value += 1; 会报错，Binding类型不支持修改
9. })
10. }
11. }

13. @Entry
14. @ComponentV2
15. struct CompV2 {
16. @Local number1: number = 5;
17. @Local number2: number = 10;

19. build() {
20. Column() {
21. Text('parent component')

23. CustomButton(
24. // 对于UIUtils.makeBinding函数的第一个参数需要传入GetterCallback
25. UIUtils.makeBinding<number>(
26. () => this.number1 // GetterCallback
27. )
28. )
29. }
30. }
31. }
```

## SetterCallback20+

支持设备PhonePC/2in1TabletTVWearable

type SetterCallback<T> = (newValue: T) => void

设置值的回调方法。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| newValue | T | 是 | 类型为T的参数。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Binding, MutableBinding, UIUtils } from '@kit.ArkUI';

3. @Builder
4. function CustomButton(num2: MutableBinding<number>) {
5. Row() {
6. Button(`Custom Button: ${num2.value}`)
7. .onClick(() => {
8. // MutableBinding支持可变，可以修改num2.value
9. num2.value += 1;
10. })
11. }
12. }

14. @Entry
15. @ComponentV2
16. struct CompV2 {
17. @Local number1: number = 5;
18. @Local number2: number = 10;

20. build() {
21. Column() {
22. Text('parent component')

24. CustomButton(
25. // 对于UIUtils.makeBinding函数的第二个参数需要传入SetterCallback
26. UIUtils.makeBinding<number>(
27. () => this.number2, // GetterCallback
28. (val: number) => {
29. this.number2 = val;
30. }) // SetterCallback 必须提供，否则触发时会造成运行时错误
31. )
32. }
33. }
34. }
```

## Binding<T>20+

支持设备PhonePC/2in1TabletTVWearable

只读数据绑定的泛型类，可以绑定任意类型的数据。

### value20+

支持设备PhonePC/2in1TabletTVWearable

get value(): T

提供get访问器，用于获取绑定的值。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回值类型为泛型参数T，与Binding<T>定义的类型一致。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Binding, MutableBinding, UIUtils } from '@kit.ArkUI';

3. @Builder
4. function CustomButton(num1: Binding<number>) {
5. // CustomButton的第一个参数为Binding，一个只读数据绑定的泛型类
6. Row() {
7. // num1.value Binding类可以使用绑定的值
8. Button(`Custom Button: ${num1.value}`)
9. .onClick(() => {
10. // num1.value += 1; 会报错，只读数据绑定的泛型类不能修改值
11. })
12. }
13. }

15. @Entry
16. @ComponentV2
17. struct CompV2 {
18. @Local number1: number = 5;
19. @Local number2: number = 10;

21. build() {
22. Column() {
23. Text('parent component')

25. CustomButton(
26. UIUtils.makeBinding<number>(
27. () => this.number1 // GetterCallback
28. )
29. )
30. }
31. }
32. }
```

## MutableBinding<T>20+

支持设备PhonePC/2in1TabletTVWearable

可变数据绑定的泛型类，允许对绑定值进行读写操作，提供完整的get和set访问器。

### value20+

支持设备PhonePC/2in1TabletTVWearable

set value(newValue: T)

提供set访问器，用于设置当前绑定值的值。构造MutableBinding类实例时必须提供set访问器，否则触发set访问器会造成运行时错误。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| newValue | T | 是 | 参数类型为泛型参数T，与MutableBinding<T>定义的类型一致。 |

### value20+

支持设备PhonePC/2in1TabletTVWearable

get value(): T

提供get访问器，用于获取当前绑定值。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回值类型为泛型参数T，与Binding<T>定义的类型一致。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { Binding, MutableBinding, UIUtils } from '@kit.ArkUI';

3. @Builder
4. function CustomButton(num2: MutableBinding<number>) {
5. // CustomButton的第二个参数为MutableBinding，一个可变数据绑定的泛型类
6. Row() {
7. Button(`Custom Button: ${num2.value}`)
8. .onClick(() => {
9. // 可变数据绑定的泛型类可以修改绑定的值
10. num2.value += 1;
11. })
12. }
13. }

15. @Entry
16. @ComponentV2
17. struct CompV2 {
18. @Local number1: number = 5;
19. @Local number2: number = 10;

21. build() {
22. Column() {
23. Text('parent component')

25. CustomButton(
26. UIUtils.makeBinding<number>(
27. () => this.number2, // GetterCallback
28. (val: number) => {
29. this.number2 = val;
30. }) // SetterCallback 必须提供，否则触发时会造成运行时错误
31. )
32. }
33. }
34. }
```
