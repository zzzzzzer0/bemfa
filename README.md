# Bemfa (巴法云) for Home Assistant

巴法云 Home Assistant 自定义集成，支持将 Home Assistant 实体同步到[巴法云](https://cloud.bemfa.com/)平台。

## 更新说明 (v1.5.0)

- 适配 Home Assistant 2026.04+ 版本
- 修复 `STATE_IDLE`、`STATE_CLEANING`、`STATE_LOCKED` 等已删除常量的兼容性问题

## 支持的实体

| HA 实体 | 巴法云设备 |
|---------|-----------|
| switch, input_boolean, automation, script, siren, humidifier, remote | 开关 |
| camera | 开关（idle=关, 其它=开）|
| media_player | 开关（playing=开, 其它=关）|
| lock | 开关（locked=关, 其它=开）|
| scene | 开关（始终为关，可触发）|
| group | 开关 |
| vacuum | 开关 |
| light | 灯（支持亮度、色温、RGB）|
| fan | 风扇（支持档位、摇头）|
| cover | 窗帘（支持位置）|
| climate | 空调（支持模式、温度、风速、扫风）|
| sensor（按区域分组）| 传感器（温度、湿度、光照、PM2.5、CO2）|
| binary_sensor | 传感器 |

## 安装

### HACS 安装（推荐）

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=zzzzzzer0&repository=bemfa)

或手动添加：HACS → 集成 → 右上角菜单 → 自定义存储库 → 填入 `https://github.com/zzzzzzer0/bemfa`，类型选择「集成」。

### 手动安装

将 `custom_components/bemfa/` 目录复制到 Home Assistant 配置目录下的 `custom_components/bemfa/` 中，然后重启 Home Assistant。

```bash
cd /path/to/your/ha-config
git clone https://github.com/zzzzzzer0/bemfa.git /tmp/bemfa
cp -r /tmp/bemfa/custom_components/bemfa custom_components/
rm -rf /tmp/bemfa
```

## 配置

1. 在 Home Assistant 中：设置 → 设备与服务 → 添加集成 → 搜索 "Bemfa"
2. 输入你的[巴法云 UID](https://cloud.bemfa.com/)（32位十六进制字符串）
3. 配置完成后，通过集成的「选项」来创建/修改/删除同步

## 致谢

基于 [@larry-wong/bemfa](https://github.com/larry-wong/bemfa) 修改适配。
