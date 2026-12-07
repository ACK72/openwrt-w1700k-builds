# W1700K OpenWrt

**[Release firmware](../../releases/latest)** · [RC firmware](../../releases)

Custom `w1700k` firmware for the Gemtek W1700K HW2.1.\
This project builds images that include OpenWrt, Airoha NPU firmware, and additional packages.

In LuCI's **Attended Sysupgrade**, use **Check for GitHub firmware** to select and install a stable or RC image.

Images up to December 2026 were named `w1700k-oc` and `w1700k-oc-rc`. Their upgrade check lists only those
names, so install the first `w1700k` or `w1700k-rc` image once through **System → Backup / Flash Firmware**;
settings can be kept. Later images find newer releases themselves.

The CPU runs at up to 1.2 GHz. The `w1700k-oc` images always ran at up to 1.4 GHz; the 1.25–1.4 GHz steps
are now opt-in because not every unit is stable at them. Test with
`echo 1 > /sys/devices/system/cpu/cpufreq/boost`, then keep it across reboots and upgrades with
`uci set cpufreq.settings.boost='1'; uci commit cpufreq; /etc/init.d/cpufreq restart`.

See [network steering](docs/network-steering.md) for IRQ/NAPI placement and optional RPS/RFS configuration.
See [STA control diagnostics](docs/sta-control-diagnostics.md) for optional beacon, MCU and RX timing measurements.
See [channel switches and TX](docs/channel-switch-tx.md) for why scans used to stall Wi-Fi on every band and the counters that show it.
See [offload counters and shared resources](docs/offload-behavior.md) for NPU counter coverage, IPv6 source-MAC slot limits and hardware LRO behavior.
See [official kmod compatibility](docs/kmod-compatibility.md) for which official kmods work on this kernel and how kernel ABI changes are reviewed.

## Based on

Based on the work of [OpenW1700k](https://github.com/OpenWRT-fanboy/OpenW1700k), [Gemtek-W1700K-6.18](https://github.com/Gilly1970/Gemtek-W1700K-6.18), and [w1700k/builds](https://github.com/w1700k/builds).
