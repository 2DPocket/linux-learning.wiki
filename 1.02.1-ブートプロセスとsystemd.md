
### systemd ターゲット表
| アーキテクチャ | systemdのターゲット切り替えコマンド |
| --- | --- |
| システム停止 | `systemctl isolate poweroff.target` |
| シングルユーザーモード | `systemctl isolate rescue.target` |
| マルチユーザーモード | `systemctl isolate multi-user.target` |
| グラフィカルログイン | `systemctl isolate graphical.target` |
| OSの再起動 | `systemctl isolate reboot.target` |
| 緊急モード | `systemctl isolate emergency.target` |

# 参考
- [systemctlコマンドの使い方とsystemdとは｜statusとエラー原文](https://www.r-jc.jp/news-blog/7442/systemctl%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9%E3%81%A8systemd%E3%81%A8%E3%81%AFstatus%E3%81%A8%E3%82%A8%E3%83%A9%E3%83%BC%E5%8E%9F%E6%96%87/)