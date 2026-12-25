# Xiaomi 13 Pro (`nuwa`) — crDroid 12.12 Droidspaces Kernel Builder

Builds a kABI-compatible `Image` for Xiaomi 13 Pro (`nuwa`) running **crDroid 12.12 (Android 16)** from the exact stock ROM kernel commit with Droidspaces kernel requirements enabled.

## Provenance
- **Kernel source:** `crdroidandroid/android_kernel_xiaomi_sm8550` @ `d1a152cb558356635f7b5129fda055dcdac13bbd` (`5.15.211-gd1a152cb5583`)
- **KernelSU Next:** `KernelSU-Next/KernelSU-Next` @ `5dfc3359e1cf2f4d953c74205c8d06e6eaadbec0` (UAPI 4, matches manager `v3.4.0`, with SuSFS v2.3.0)
- **Compiler:** Official AOSP `clang-r563880c` (`android-16.0.0_r4`, Clang 21.0.0)
- **Base config:** Live `/proc/config.gz` dumped from `nuwa` running crDroid 12.12
- **kABI patch:** Official Droidspaces `001.GKI-below-6.12-fix_sysvipc_kabi_6_7_8.patch` (uses free `ANDROID_KABI_RESERVE(6, 7, 8)` slots; preserves slot 1 used by SuSFS)

## Enabled Droidspaces ABI-Safe Options
- **Mandatory IPC & Namespaces:** `CONFIG_SYSVIPC`, `CONFIG_POSIX_MQUEUE`, `CONFIG_IPC_NS`, `CONFIG_PID_NS`
- **Hardware Access & NAT:** `CONFIG_DEVTMPFS`, `CONFIG_NETFILTER_XT_MATCH_ADDRTYPE`
- **Unprivileged / Sandboxing / Docker:** `CONFIG_USER_NS`
- **IPv6 NAT & Macvlan:** `CONFIG_IP6_NF_NAT`, `CONFIG_IP6_NF_TARGET_MASQUERADE`, `CONFIG_MACVLAN`
- **UFW:** `CONFIG_IP_NF_TARGET_REJECT`, `CONFIG_IP6_NF_TARGET_REJECT`, `CONFIG_NETFILTER_XT_TARGET_LOG`, `CONFIG_NETFILTER_XT_MATCH_RECENT`
- **Fail2Ban:** `CONFIG_IP_SET`, `CONFIG_IP_SET_HASH_IP`, `CONFIG_IP_SET_HASH_NET`, `CONFIG_NETFILTER_XT_SET`
- **NixOS:** `CONFIG_TMPFS_POSIX_ACL`, `CONFIG_TMPFS_XATTR`
- **Intentionally kept OFF:** `CONFIG_CFS_BANDWIDTH`, `CONFIG_CGROUP_PIDS` (break GKI 5.15 kABI with prebuilt vendor modules)
