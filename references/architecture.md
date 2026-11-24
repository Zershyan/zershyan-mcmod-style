# 主类与双端结构

## 双端隔离

**按加载器分代，两种写法不可混用。**

### NeoForge 1.21.1

该版本模板通过构造器注入 `IEventBus`、`Dist`、`ModContainer`，以 `dist.isClient()` 判断物理端。这是构造器接入方式的差异，不是说 Forge 没有 Dist 类型；其他 NeoForge 版本先核实注入接口。

```java
@Mod(<ModId>.MODID)
public class <ModId> {
    public static final String MODID = "<modid>";
    public static final Logger LOGGER = LoggerFactory.getLogger(<ModId>.class);

    public <ModId>(IEventBus modEventBus, Dist dist, ModContainer modContainer) {
        IEventBus neoEventBus = NeoForge.EVENT_BUS;

        <ModId>Items.doRegister(modEventBus);
        <ModId>Packets.doRegister(modEventBus);
        <ModId>Sounds.doRegister(modEventBus);
        <ModId>Commands.doRegister(neoEventBus);
        <ModId>Configs.doRegister(modContainer);

        if (dist.isClient()) {
            <ModId>Overlays.doRegister(modEventBus);
            <ModId>KeyMappings.doRegister(modEventBus);
        }
    }

    public static ResourceLocation id(String path) {
        return ResourceLocation.fromNamespaceAndPath(MODID, path);
    }
}
```

### Forge（1.20.1）

Forge 47.3.4 模板使用无参入口，通过 `FMLJavaModLoadingContext` 获取 mod 总线，用 `DistExecutor.unsafeRunWhenOn` 隔离客户端；不要照搬 NeoForge 构造器注入。

```java
@Mod(<ModId>.MODID)
public class <ModId> {
    public static final String MODID = "<modid>";
    public static final Logger LOGGER = LoggerFactory.getLogger(<ModId>.class);

    public <ModId>() {
        IEventBus modBus = FMLJavaModLoadingContext.get().getModEventBus();
        IEventBus forgeBus = MinecraftForge.EVENT_BUS;

        <ModId>Configs.doRegister();
        <ModId>Items.doRegister(modBus);
        <ModId>Commands.doRegister(forgeBus, modBus);

        DistExecutor.unsafeRunWhenOn(Dist.CLIENT, () -> () -> {
            <ModId>Overlays.doRegister(modBus);
            <ModId>KeyMappings.doRegister(modBus);
        });
    }
}
```

## 主类职责

- 主类**只编排** `doRegister(...)` 调用与启动上下文，不直接写底层注册细节（不出现散落的 `addListener(...)`、`registerConfig(...)`、`DeferredRegister.register(...)`）。
- 构造器开头先把总线收进局部变量：NeoForge 写 `IEventBus neoEventBus = NeoForge.EVENT_BUS;`，Forge 写 `IEventBus modBus = FMLJavaModLoadingContext.get().getModEventBus();` 与 `IEventBus forgeBus = MinecraftForge.EVENT_BUS;`；后续注册只传局部变量，不重复写加载器常量。
- 注册调用按**整行字符串长度升序**排列，长度相同按类名字母序，组内不留空行；兼容工厂行长最长，自然落在末尾。阶梯式排版便于扫读，也避免漏看短行。
- 客户端专属注册必须在 `dist.isClient()`（或 `DistExecutor.unsafeRunWhenOn`）内部，避免专用服务器链接客户端类。

## 主类固定成员

```java
public static final String MODID = "<modid>";
public static final Logger LOGGER = LoggerFactory.getLogger(<ModId>.class);

public static ResourceLocation id(String path) {
    return ResourceLocation.fromNamespaceAndPath(MODID, path);
}
```

以上 `id()` 为 NeoForge 1.21.1 写法；Forge 1.20.1 返回 `new ResourceLocation(MODID, path)`，仍统一放在主类，不另建重复门面。`LOGGER` 与 `id()` 的完整规范见 [logging-and-util.md](logging-and-util.md)。

## 完成前检查

- 客户端注册是否都在分端判断内？
- 通用代码是否静态引用了客户端专属类？
- 每个注册领域是否都通过唯一的 `doRegister(...)` 入口？主类是否混入了底层注册调用？
- 注册调用是否按行长升序排列，总线是否都走构造器开头的局部变量？
- 事件总线是否挂对了（mod 总线 vs forge 总线）？