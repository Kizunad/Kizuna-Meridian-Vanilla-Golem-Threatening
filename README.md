# 傀儡（Vanilla Golem Threatening）

村里的傀儡由傀儡师照看。本仓现在提供傀儡工作台、傀儡师职业和傀儡师住处结构；傀儡本身的身体、召唤和战斗以后接着
往这里加。文档见 [docs/wiki/Home.md](docs/wiki/Home.md)。

## 构建与测试

不需要维护者用的 kz 脚本。装好 JDK 25，把 [Kizuna-Meridian-Mod-Framework](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework) 和本仓克隆到同一个目录，在本仓目录运行：

```sh
python3 ../Kizuna-Meridian-Mod-Framework/scripts/siblings.py
./gradlew test
```

`siblings.py` 克隆缺的兄弟仓，并编好编译时要读的别的仓 JAR。GameTest、客户端验收和提 PR 的约定见[参与开发](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework/blob/main/CONTRIBUTING.md)。
