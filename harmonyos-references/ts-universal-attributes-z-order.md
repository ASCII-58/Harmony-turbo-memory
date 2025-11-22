---
title: Z序控制-基础属性-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-z-order
generated: '2025-10-18 04:38:01'
---

组件的Z序，设置组件的堆叠顺序。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## zIndex

支持设备PhonePC/2in1TabletTVWearable

zIndex(value: number): T

设置组件的堆叠顺序。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 同一容器中兄弟组件显示层级关系。zIndex值越大，显示层级越高，即zIndex值大的组件会覆盖在zIndex值小的组件上方。当不涉及新增或减少兄弟节点，动态改变zIndex时会在zIndex改变前层级顺序的基础上进行稳定排序。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置组件堆叠顺序）

该示例通过zIndex设置组件堆叠顺序。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ZIndexExample {
5. build() {
6. Column() {
7. Stack() {
8. // stack会重叠组件，默认后定义的在最上面，具有较高zIndex值的元素在zIndex较小的元素前面
9. Text('1, zIndex(2)')
10. .size({ width: '40%', height: '30%' }).backgroundColor(0xbbb2cb)
11. .zIndex(2)
12. Text('2, default zIndex(1)')
13. .size({ width: '70%', height: '50%' }).backgroundColor(0xd2cab3).align(Alignment.TopStart)
14. .zIndex(1)
15. Text('3, zIndex(0)')
16. .size({ width: '90%', height: '80%' }).backgroundColor(0xc1cbac).align(Alignment.TopStart)
17. .zIndex(0)
18. }.width('100%').height(200)
19. }.width('100%').height(200)
20. }
21. }
```

Stack容器内子组件不设置zIndex的效果。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163905.84865829033170943417061019068186:50001231000000:2800:4EFB8853FD82631F778D8EE6A2599D7F2EE1084694E126537B0B6224759DE3C4.png)

Stack容器子组件设置zIndex后的效果。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163905.09698005526200406830510189109651:50001231000000:2800:D2B8D36D9EAE100CFB09265838ED865989826AF470F93062C1FE9E7030D99DDE.png)

### 示例2（动态修改zIndex属性）

该示例使用Button组件动态修改zIndex属性。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ZIndexExample {
5. @State zIndex_ : number = 0
6. build() {
7. Column() {
8. // 点击Button改变zIndex后，在点击Button前的层级顺序上根据zIndex进行稳定排序。
9. Button("change Text2 zIndex")
10. .onClick(()=>{
11. this.zIndex_ = (this.zIndex_ + 1) % 3;
12. })
13. Stack() {
14. Text('1, zIndex(1)')
15. .size({ width: '70%', height: '50%' }).backgroundColor(0xd2cab3).align(Alignment.TopStart)
16. .zIndex(1)
17. Text('2, default zIndex(0), now zIndex:' + this.zIndex_)
18. .size({ width: '90%', height: '80%' }).backgroundColor(0xc1cbac).align(Alignment.TopStart)
19. .zIndex(this.zIndex_)
20. }.width('100%').height(200)
21. }.width('100%').height(200)
22. }
23. }
```

不点击Button修改zIndex值的效果。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163905.34004796494217858888922118928042:50001231000000:2800:661AC4E123031895D89F238BAFBC8DAFA5207E3A664AAFC5442BA427BCE9FC63.png)

点击Button动态修改zIndex，使Text1和Text2的zIndex相等，因为在点击Button前的层级顺序上根据zIndex进行稳定排序，层级顺序不发生改变。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163905.35419538714529346855847938863384:50001231000000:2800:82A97C0E6B8B427617AF61A71C312472EA8D7F4963251B7FA027300169B0D4AF.png)

点击Button动态修改zIndex，使Text2的zIndex大于Text1，层级顺序发生改变。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163905.81204385233904090031428495242842:50001231000000:2800:F3A4C748E27C29C32E52548F8FD16C0CC5E5C700B0CECBB39E379E1FAD2AD429.png)
