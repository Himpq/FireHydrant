# FireHydrant

[Himpq](https://github.com/Himpq) · [FireHydrant contributors](https://github.com/Himpq/FireHydrant/graphs/contributors) · [MIT License](LICENSE)

## 研究署名与引用 / Research attribution

FireHydrant 记录了我们在索尼相机上做过的固件分析和实机实验。我们欢迎你复现实验、验证结论，也欢迎你在其他机型上尝试自己的实现。

如果这里的研究帮你找到了一个偏移、理清了一条调用链，或解决了一个问题，希望你在用到它的地方留下研究者的名字和原文链接。写在源码注释里就很好。移植到其他机型时，也欢迎注明你在哪台相机、哪个固件版本上验证过。

FireHydrant documents our firmware research and experiments on Sony cameras. We welcome independent implementations, attempts to reproduce our results, and ports to other models.

If a note here helped you locate an offset, trace a call chain, or fix a problem, please credit the researchers and link to the original note where you use the finding. A source comment works well. For ports, it also helps to name the camera and firmware version you tested.

### 引用示例 / Example

> Himpq / FireHydrant — [A6700 OpenGate live-view bands after switching from stills to movie](https://github.com/Himpq/FireHydrant/blob/main/opengate_glitch/README.md) (ILCE-6700, firmware 2.00)

复用代码或文档时，请按 [MIT 许可证](LICENSE) 保留版权及许可声明。以上研究引用方式是我们的建议。

When reusing code or documentation, please retain the copyright and permission notices as required by the [MIT License](LICENSE). The citation format above is a suggestion.

## 研究来源与致谢 / Research credits

感谢以下项目的作者和贡献者公开他们的工具与研究记录。

We thank the authors and contributors of these projects for sharing their tools and findings.

| 项目 / Project | 参考内容 / Research and tools |
| --- | --- |
| [ma1co/fwtool.py](https://github.com/ma1co/fwtool.py) | 固件解包、分区与文件系统提取 / Firmware unpacking and extraction of partitions and filesystems |
| [ma1co/Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE/) | 索尼相机 USB/PTP 通信与鉴权 / Sony USB/PTP communication and authentication |
| [YuuLuo/a7c2-service-preload](https://github.com/YuuLuo/a7c2-service-preload) | Jiritsu 通道与 `libJit.so` 加载入口 / Jiritsu and the `libJit.so` loading path (CC BY-SA 4.0) |
| [MDHan/a7c2-fl23-macos](https://github.com/MDHan/a7c2-fl23-macos) | A7C II FL2/FL3 工具与流程记录 / A7C II FL2/FL3 tooling and workflow notes |
| [ArcaneLantern/a7iv-open-gate-test](https://github.com/ArcaneLantern/a7iv-open-gate-test) | A7 IV OpenGate、5.7K 录制与 Jiritsu 运行期补丁 / A7 IV OpenGate, 5.7K recording and Jiritsu runtime patches |
| [ArcaneLantern/a6700-open-gate-test](https://github.com/ArcaneLantern/a6700-open-gate-test) · [resaviewsgit](https://github.com/resaviewsgit) | ArcaneLantern 的 4K 与 5.76K OpenGate 研究，resaviewsgit 分享的 A6700 初始移植 / ArcaneLantern’s 4K and 5.76K OpenGate research and the initial A6700 port shared by resaviewsgit |

## 补充研究来源 / Missing a reference?

发现遗漏或署名有误，欢迎把链接或研究资料发到 [himpq@himpqblog.cn](mailto:himpq@himpqblog.cn)。只发链接就可以，也欢迎替其他研究者补充。

If a credit is missing or incorrect, email [himpq@himpqblog.cn](mailto:himpq@himpqblog.cn). A link is enough. You’re welcome to share someone else’s work, too.

---

[给开源社区的几段话](https://github.com/Himpq/Pilot/blob/main/NOTICE.md#给开源社区的几段话) · [A Few Words for the Open-Source Community](https://github.com/Himpq/Pilot/blob/main/NOTICE.md#a-few-words-for-the-open-source-community)
