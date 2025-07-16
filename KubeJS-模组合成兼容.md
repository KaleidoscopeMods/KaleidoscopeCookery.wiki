```js
ServerEvents.recipes(event => {
    // 炒锅配方添加
    event.recipes.kaleidoscope_cookery.pot(
        // 产物，可以设定数量
        "minecraft:apple",
        // 原料，最大支持 9 物品输入，无序合成
        [
            "minecraft:apple", "minecraft:apple", "minecraft:apple"
        ],
        // 取出时需要的工具，设置为 minecraft:air 则不需要工具
        // 可选参数，默认为 minecraft:air
        "minecraft:apple",
        // 烹饪时间，单位为 tick
        // 可选参数，默认为 200
        500,
        // 翻炒次数
        // 可选参数，默认为 3
        5
    );

    // 切菜板配方添加
    event.recipes.kaleidoscope_cookery.chopping_board(
        // 产物，物品数量只能为 1
        "minecraft:apple",
        // 输出，物品数量不限
        "minecraft:stone",
        // 必填参数，用来在切菜时显示菜板上的模型
        // 比如我这里填写的是 kaleidoscope_cookery:raw_cow_offal，下面的 cut_count 为 4
        // 那么就会尝试寻找：
        // kaleidoscope_cookery/models/raw_cow_offal/0.json
        // kaleidoscope_cookery/models/raw_cow_offal/1.json
        // kaleidoscope_cookery/models/raw_cow_offal/2.json
        // kaleidoscope_cookery/models/raw_cow_offal/3.json
        // kaleidoscope_cookery/models/raw_cow_offal/4.json
        // 这五个模型文件来显示切菜模型
        "kaleidoscope_cookery:raw_cow_offal",
        // 切菜次数
        // 可选参数，默认为 4
        4
    );

    // 汤锅配方添加
    event.recipes.kaleidoscope_cookery.stockpot(
        // 产物，可以设定数量，最大为 9
        "minecraft:apple",
        // 原料，最大支持 9 物品输入，无序合成
        [
            "minecraft:apple", "minecraft:apple", "minecraft:apple"
        ],
        // 汤底，可选参数，默认为 minecraft:water
        // 可填参数：
        // minecraft:water
        // minecraft:lava
        // minecraft:axolotl_bucket
        // minecraft:cod_bucket
        // minecraft:salmon_bucket
        // minecraft:tropical_fish_bucket
        // minecraft:pufferfish_bucket
        // minecraft:tadpole_bucket
        "minecraft:lava",
        // 烹调时间，单位为 tick
        // 可选参数，默认为 300
        1000,
        // 烹饪中汤锅显示的材质，16x16 PNG 图片
        // 可选参数，默认为 kaleidoscope_cookery:stockpot/default_cooking
        "minecraft:block/stone",
        // 烹调完成时汤锅显示的材质，16x16 PNG 图片
        // 可选参数，默认为 kaleidoscope_cookery:stockpot/default_finished
        "minecraft:block/stone",
        // 烹饪中汤锅表面漂浮粒子的颜色，RGB 值
        // 可选参数，默认为 0xFFECC3
        0x555555,
        // 烹调完成时汤锅表面漂浮粒子的颜色，RGB 值
        // 可选参数，默认为 0xF4AA8B
        0xAAAAAA,
    )
})
```