# nfc-hce-uid-changer

Change the HCE (Host Card Emulation) UID of a rooted Android device at runtime — no reboot and no NFC toggle required. A self-contained guide with the full Java source, build steps, usage and troubleshooting.

在已 root 的 Android 设备上**运行时修改 HCE（主机卡模拟）的 UID，无需重启、无需开关 NFC**。本仓库自包含原理、完整 Java 源码、编译、运行与排障。

在已 root 的 Android 裝置上**執行階段修改 HCE（主機卡模擬）的 UID，無需重啟、無需開關 NFC**。本倉庫自包含原理、完整 Java 原始碼、編譯、執行與排錯。

---

## English

### How it works in one sentence

The UID presented by HCE during the Type A anti-collision stage maps to the NCI configuration parameter **`0x33` (LA_NFCID1, 4 bytes)** inside the NFC Controller (NFCC). Editing the config file requires the stack to reinitialize (a reboot or NFC toggle). Instead, this tool runs as root through `app_process` and reflects into the hidden system API `INfcAdapter.sendVendorNciMessage()` to send a standard NCI `CORE_SET_CONFIG` command straight to the NFCC while it is running. Combined with pausing and resuming RF discovery, the next tap takes effect immediately without a reboot.

### Prerequisites

- A rooted Android device (Magisk, KernelSU or APatch all work).
- An NFC stack using the standard NCI architecture.
- NFC is turned on.

### Background

- **Why the HCE UID changes by default:** under the Android HCE spec, an HCE device is treated as having a random UID. Most devices regenerate a random UID on every RF activation or every boot, so readers should not treat the HCE UID as a fixed identity. This tool forces it to a fixed 4-byte value that can be changed at any time.
- **NCI and the key parameter:** NCI (NFC Controller Interface) is the standard messaging protocol between the host (DH) and the NFCC. In the Core group (GID=0), `OID 0x02 = CORE_SET_CONFIG` and `OID 0x03 = CORE_GET_CONFIG`. Parameter `0x33 = LA_NFCID1` is the Type A NFCID1/UID; it supports 4/7/10 bytes, and this tool always uses 4 bytes (8 hex digits).
- **Hidden system API (all called by reflection):** `android.nfc.INfcAdapter` is an `@hide` system AIDL. The relevant methods are `sendVendorNciMessage`, `registerVendorExtensionCallback`, `unregisterVendorExtensionCallback`, `pausePolling`, `resumePolling` and `getState`.
- **Why root works:** NfcService gates these methods behind admin permission checks (AOSP requires the signature-level `WRITE_SECURE_SETTINGS`). A root-shell `app_process` runs as UID 0, so Android permission checks pass and no `SecurityException` is thrown; it also runs outside the app sandbox and can freely reflect `@hide` APIs.
- **Why pause then resume polling:** while RF Discovery is running the NFCC is performing anti-collision with the current UID, so changing the config is unreliable. The transaction is: `pausePolling(10000)` → `CORE_SET_CONFIG` then `CORE_GET_CONFIG` readback → `resumePolling` → readback again to confirm the stack did not overwrite it.

### Commands

The single-file tool supports three commands: `get` (read the controller UID), `set XXXXXXXX` (write the UID without a reboot), and `watch <dir>` (an optional daemon that rewrites the UID automatically whenever the system resets it).

### Limitations

- Only 4-byte (single-level) UIDs are handled; 7/10-byte UIDs are not supported.
- Only the Type A anti-collision UID is changed. SAK/ATQA are not modified, and no card data area or keys are emulated, so readers needing full card protocol interaction cannot be satisfied by this alone.
- Whether arbitrary values can be written and whether a runtime-fixed UID is supported ultimately depends on the NFCC firmware. A few firmwares lock `0x33` or only allow it during initialization, in which case this approach does not work.
- HCE AID routing and payment-app behavior are not changed.

---

## 简体中文

### 一句话原理

HCE 在 Type A 防冲突阶段向读卡器出示的 UID，对应 NFC 控制器（NFCC）里的 NCI 配置参数 **`0x33`（LA_NFCID1，4 字节）**。改配置文件需要协议栈重新初始化（重启或开关 NFC）；本方案以 root 身份通过 `app_process` 反射调用系统隐藏接口 `INfcAdapter.sendVendorNciMessage()`，在运行中直接向 NFCC 发送标准 NCI `CORE_SET_CONFIG` 命令改写该参数，配合暂停/恢复射频发现，下一次刷卡立即生效，无需重启。

### 适用前提

- 已 root 的 Android 设备（Magisk / KernelSU / APatch 均可）。
- NFC 协议栈为标准 NCI 架构。
- NFC 处于开启状态。

### 背景知识

- **HCE 的 UID 为什么默认会变：** 按 Android HCE 规范，HCE 设备应被视为具有随机 UID，多数设备在每次射频激活或每次开机时由 NFCC 重新生成随机 UID，读卡器本不应把它当作固定身份。本方案把它强制成一个可随时更换的固定 4 字节值。
- **NCI 与关键参数：** NCI 是主 CPU（DH）与 NFCC 之间的标准消息协议。Core 组（GID=0）中 `OID 0x02 = CORE_SET_CONFIG`、`OID 0x03 = CORE_GET_CONFIG`；参数 `0x33 = LA_NFCID1` 即 Type A 的 NFCID1/UID，支持 4/7/10 字节，本方案固定使用 4 字节（8 位十六进制）。
- **系统隐藏接口（全部反射调用）：** `android.nfc.INfcAdapter` 是 `@hide` 的系统 AIDL，相关方法包括 `sendVendorNciMessage`、`registerVendorExtensionCallback`、`unregisterVendorExtensionCallback`、`pausePolling`、`resumePolling`、`getState`。
- **root 为什么能调通：** NfcService 对这些方法做 admin 权限校验（AOSP 要求 signature 级的 `WRITE_SECURE_SETTINGS`）。root shell 启动的 `app_process` 进程 UID=0，权限检查全部放行，不会抛 `SecurityException`，且运行在应用沙箱之外，可自由反射 `@hide` 接口。
- **为什么先 pause 再 resume：** 射频发现运行期间 NFCC 正按当前 UID 防冲突，此时改配置不可靠。事务序列为 `pausePolling(10000)` → `CORE_SET_CONFIG` 并 `CORE_GET_CONFIG` 读回 → `resumePolling` → 再次读回确认未被覆盖。

### 命令

单文件工具支持三个命令：`get`（读控制器 UID）、`set XXXXXXXX`（不重启写 UID）、`watch <目录>`（可选守护，UID 被系统重置时自动回写）。

### 边界与限制

- 只处理 4 字节（单级）UID，不支持 7/10 字节。
- 只改 Type A 防冲突层 UID，不修改 SAK/ATQA，不模拟卡片数据区或密钥；需要完整卡片协议交互的读卡器无法仅靠本方案通过。
- 能否写入任意值、是否支持运行时固定，最终取决于 NFCC 固件；少数固件锁死 `0x33` 或只允许初始化阶段写入，此路不通。
- 不改变 HCE 的 AID 路由与支付应用行为。

---

## 繁體中文

### 一句話原理

HCE 在 Type A 防衝突階段向讀卡器出示的 UID，對應 NFC 控制器（NFCC）裡的 NCI 組態參數 **`0x33`（LA_NFCID1，4 位元組）**。改組態檔需要協定堆疊重新初始化（重啟或開關 NFC）；本方案以 root 身分透過 `app_process` 反射呼叫系統隱藏介面 `INfcAdapter.sendVendorNciMessage()`，於執行階段直接向 NFCC 發送標準 NCI `CORE_SET_CONFIG` 命令改寫該參數，配合暫停/恢復射頻探索，下一次刷卡立即生效，無需重啟。

### 適用前提

- 已 root 的 Android 裝置（Magisk / KernelSU / APatch 均可）。
- NFC 協定堆疊為標準 NCI 架構。
- NFC 處於開啟狀態。

### 背景知識

- **HCE 的 UID 為什麼預設會變：** 按 Android HCE 規範，HCE 裝置應被視為具有隨機 UID，多數裝置在每次射頻激活或每次開機時由 NFCC 重新產生隨機 UID，讀卡器本不應把它當作固定身分。本方案將其強制為可隨時更換的固定 4 位元組值。
- **NCI 與關鍵參數：** NCI 是主機（DH）與 NFCC 之間的標準訊息協定。Core 組（GID=0）中 `OID 0x02 = CORE_SET_CONFIG`、`OID 0x03 = CORE_GET_CONFIG`；參數 `0x33 = LA_NFCID1` 即 Type A 的 NFCID1/UID，支援 4/7/10 位元組，本方案固定使用 4 位元組（8 位十六進位）。
- **系統隱藏介面（全部反射呼叫）：** `android.nfc.INfcAdapter` 是 `@hide` 的系統 AIDL，相關方法包括 `sendVendorNciMessage`、`registerVendorExtensionCallback`、`unregisterVendorExtensionCallback`、`pausePolling`、`resumePolling`、`getState`。
- **root 為什麼能調通：** NfcService 對這些方法做 admin 權限校驗（AOSP 要求 signature 級的 `WRITE_SECURE_SETTINGS`）。root shell 啟動的 `app_process` 程序 UID=0，權限檢查全部放行，不會拋 `SecurityException`，且執行於應用沙箱之外，可自由反射 `@hide` 介面。
- **為什麼先 pause 再 resume：** 射頻探索執行期間 NFCC 正按目前 UID 防衝突，此時改組態不可靠。交易序列為 `pausePolling(10000)` → `CORE_SET_CONFIG` 並 `CORE_GET_CONFIG` 讀回 → `resumePolling` → 再次讀回確認未被覆蓋。

### 命令

單檔工具支援三個命令：`get`（讀控制器 UID）、`set XXXXXXXX`（不重啟寫 UID）、`watch <目錄>`（可選常駐，UID 被系統重置時自動回寫）。

### 邊界與限制

- 只處理 4 位元組（單級）UID，不支援 7/10 位元組。
- 只改 Type A 防衝突層 UID，不修改 SAK/ATQA，不模擬卡片資料區或金鑰；需要完整卡片協定互動的讀卡器無法僅靠本方案通過。
- 能否寫入任意值、是否支援執行階段固定，最終取決於 NFCC 韌體；少數韌體鎖死 `0x33` 或只允許初始化階段寫入，此路不通。
- 不改變 HCE 的 AID 路由與支付應用行為。

---

# NCI packet example / NCI 报文实例 / NCI 封包實例

Setting the UID to `AABBCCDD` (full on-wire bytes):

```
20 02 07  01 33 04 AA BB CC DD
```

- `20`: MT=001 (Command) + GID=0 (Core); `02`: OID=CORE_SET_CONFIG; `07`: payload length 7
- `01`: one parameter; `33`: LA_NFCID1; `04`: value length 4; `AA BB CC DD`: the new UID

Success response:

```
40 02 02  00 00      # status 0; zero parameters failed
```

Get command:

```
20 03 02  01 33      # query one parameter 0x33
```

Get response:

```
40 03 08  00 01 33 04 AA BB CC DD
#         status 0 | one param | id 33 | len 4 | UID
```

---

# Full Java source / 完整 Java 源码 / 完整 Java 原始碼

Single file `NfcUidCommand.java`. Every system API is accessed by reflection; compilation only depends on the public API.

```java
package com.example.wap.nfc;

import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.content.IntentFilter;
import android.os.Binder;
import android.os.Handler;
import android.os.HandlerThread;
import android.os.IBinder;
import android.os.IInterface;
import android.os.Looper;
import android.os.Parcel;

import java.io.BufferedReader;
import java.io.File;
import java.io.FileReader;
import java.io.IOException;
import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Method;
import java.lang.reflect.Proxy;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

public final class NfcUidCommand {

    private static final String CALLBACK = "android.nfc.INfcVendorNciCallback";

    private NfcUidCommand() {
    }

    public static void main(String[] args) {
        try {
            Object adapter = getNfcAdapter();
            Class<?> adapterClass = Class.forName("android.nfc.INfcAdapter");

            if (args.length == 1 && "get".equals(args[0])) {
                System.out.println("CONTROLLER_UID=" + readUid(adapter, adapterClass));
            } else if (args.length == 2 && "set".equals(args[0])
                    && args[1].matches("[0-9A-F]{8}")) {
                setUid(adapter, adapterClass, args[1]);
                System.out.println("CONTROLLER_UID=" + args[1]);
            } else if (args.length == 2 && "watch".equals(args[0])) {
                watch(new File(args[1]), adapterClass);
            } else {
                throw new IllegalArgumentException(
                        "Usage: get | set <8 uppercase hex digits> | watch <state_dir>");
            }
            System.exit(0);
        } catch (Exception e) {
            Throwable cause = e.getCause() != null ? e.getCause() : e;
            System.err.println("NCI_ERROR=" + cause);
            System.exit(1);
        }
    }

    private static Object getNfcAdapter() throws Exception {
        Class<?> serviceManager = Class.forName("android.os.ServiceManager");
        Method getService = serviceManager.getMethod("getService", String.class);
        IBinder binder = (IBinder) getService.invoke(null, "nfc");

        Class<?> stub = Class.forName("android.nfc.INfcAdapter$Stub");
        Method asInterface = stub.getMethod("asInterface", IBinder.class);
        return asInterface.invoke(null, binder);
    }

    private static byte[] command(Object adapter, Class<?> clazz,
                                  int expectedOid, byte[] payload) throws Exception {
        Response response = new Response(expectedOid);
        Class<?> callbackClass = Class.forName(CALLBACK);

        Method register = clazz.getMethod("registerVendorExtensionCallback", callbackClass);
        Method unregister = clazz.getMethod("unregisterVendorExtensionCallback", callbackClass);
        register.invoke(adapter, response.callback);
        try {
            Method send = clazz.getMethod(
                    "sendVendorNciMessage", int.class, int.class, int.class, byte[].class);
            int status = (Integer) send.invoke(adapter, 1, 0, expectedOid, payload);
            if (status == 0 && response.latch.await(4, TimeUnit.SECONDS)
                    && response.payload != null) {
                return response.payload;
            }
            throw new IllegalStateException("NCI response unavailable, status=" + status);
        } finally {
            unregister.invoke(adapter, response.callback);
        }
    }

    private static String readUid(Object adapter, Class<?> clazz) throws Exception {
        byte[] request = new byte[]{0x01, 0x33};
        byte[] response = command(adapter, clazz, 3, request);
        if (response.length == 8 && response[0] == 0 && response[1] == 1
                && response[2] == 0x33 && response[3] == 4) {
            StringBuilder sb = new StringBuilder();
            for (int i = 4; i < 8; i++) {
                sb.append(String.format("%02X", response[i] & 0xFF));
            }
            return sb.toString();
        }
        throw new IllegalStateException("CORE_GET_CONFIG returned unsupported NFCID1");
    }

    private static void setUid(Object adapter, Class<?> clazz, String uid) throws Exception {
        clazz.getMethod("pausePolling", int.class).invoke(adapter, 10000);
        try {
            byte[] payload = new byte[]{0x01, 0x33, 0x04, 0x00, 0x00, 0x00, 0x00};
            for (int i = 0; i < 4; i++) {
                payload[i + 3] =
                        (byte) Integer.parseInt(uid.substring(i * 2, i * 2 + 2), 16);
            }

            byte[] response = command(adapter, clazz, 2, payload);
            if (response.length < 1 || response[0] != 0) {
                throw new IllegalStateException("CORE_SET_CONFIG rejected NFCID1");
            }
            if (!readUid(adapter, clazz).equals(uid)) {
                throw new IllegalStateException("Controller UID readback mismatch");
            }

            clazz.getMethod("resumePolling").invoke(adapter);
            if (!readUid(adapter, clazz).equals(uid)) {
                throw new IllegalStateException("UID changed after discovery resumed");
            }
        } catch (Exception e) {
            try {
                clazz.getMethod("resumePolling").invoke(adapter);
            } catch (Exception ignored) {
            }
            throw e;
        }
    }

    private static void watch(File dir, Class<?> clazz) throws Exception {
        final Object signal = new Object();
        File lock = new File(dir, ".transaction");

        Looper.prepare();
        Context context = (Context) Class.forName("android.app.ActivityThread")
                .getMethod("getSystemContext")
                .invoke(Class.forName("android.app.ActivityThread")
                        .getMethod("systemMain").invoke(null));

        HandlerThread handlerThread = new HandlerThread("NfcUidEvents");
        handlerThread.start();
        BroadcastReceiver receiver = new BroadcastReceiver() {
            @Override
            public void onReceive(Context context, Intent intent) {
                synchronized (signal) {
                    signal.notifyAll();
                }
            }
        };
        context.registerReceiver(receiver,
                new IntentFilter("android.nfc.action.ADAPTER_STATE_CHANGED"),
                null, new Handler(handlerThread.getLooper()));

        String lastError = "";
        while (dir.isDirectory() && !new File(dir, "disable").exists()) {
            try {
                if ("1".equals(readFile(new File(dir, "enabled"))) && lock.mkdir()) {
                    try {
                        String saved = readFile(new File(dir, "uid"));
                        if (!saved.matches("[0-9A-F]{8}")) {
                            throw new IllegalStateException("Invalid saved UID");
                        }
                        Object adapter = getNfcAdapter();
                        if (((Integer) clazz.getMethod("getState").invoke(adapter))
                                .intValue() == 3
                                && !readUid(adapter, clazz).equals(saved)) {
                            setUid(adapter, clazz, saved);
                            System.out.println("UID_RESTORED=" + saved);
                        }
                    } finally {
                        lock.delete();
                    }
                }
                synchronized (signal) {
                    signal.wait(15000);
                }
            } catch (Exception e) {
                Throwable t = e.getCause() != null ? e.getCause() : e;
                String message = t.toString();
                if (!message.equals(lastError)) {
                    System.err.println(message);
                }
                lastError = message;
            }
        }
        context.unregisterReceiver(receiver);
        handlerThread.quitSafely();
    }

    private static String readFile(File file) throws IOException {
        try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
            String line = reader.readLine();
            return line == null ? "" : line.trim();
        }
    }

    private static final class Response extends Binder {
        final CountDownLatch latch = new CountDownLatch(1);
        final Object callback;
        volatile byte[] payload;
        private final int responseCode;
        private final int expectedOid;

        Response(int expectedOid) throws Exception {
            this.expectedOid = expectedOid;
            Class<?> callbackClass = Class.forName(CALLBACK);
            Class<?> stubClass = Class.forName("android.nfc.INfcVendorNciCallback$Stub");
            java.lang.reflect.Field transactionField =
                    stubClass.getDeclaredField("TRANSACTION_onVendorResponseReceived");
            transactionField.setAccessible(true);
            this.responseCode = transactionField.getInt(null);

            this.callback = Proxy.newProxyInstance(callbackClass.getClassLoader(),
                    new Class<?>[]{callbackClass}, new InvocationHandler() {
                        @Override
                        public Object invoke(Object proxy, Method method, Object[] args) {
                            String name = method.getName();
                            if ("asBinder".equals(name)) {
                                return Response.this;
                            }
                            if ("toString".equals(name)) {
                                return CALLBACK;
                            }
                            if ("hashCode".equals(name)) {
                                return System.identityHashCode(proxy);
                            }
                            if ("equals".equals(name)) {
                                return proxy == args[0];
                            }
                            return null;
                        }
                    });
            attachInterface((IInterface) callback, CALLBACK);
        }

        @Override
        protected boolean onTransact(int code, Parcel data, Parcel reply, int flags) {
            if (code == INTERFACE_TRANSACTION) {
                if (reply != null) {
                    reply.writeString(CALLBACK);
                }
                return true;
            }
            data.enforceInterface(CALLBACK);
            int status = data.readInt();
            int oid = data.readInt();
            byte[] received = data.createByteArray();
            if (code == responseCode && status == 0 && oid == expectedOid) {
                this.payload = received;
                latch.countDown();
            }
            return true;
        }
    }
}
```

> Note: `Response` obtains the `TRANSACTION_onVendorResponseReceived` transaction code by reflection and only handles the response whose transaction matches, `status == 0` and the OID equals the expected OID. The callback payload is the raw NCI response payload, which releases the waiting command.

---

# Build / 编译方法 / 編譯方法

You need the Android SDK: any platform `android.jar` and `d8` from build-tools.

```bash
# 1. Compile (--release 8, only public API referenced)
javac --release 8 \
  -cp "$ANDROID_HOME/platforms/android-35.0/android.jar" \
  -d classes NfcUidCommand.java

# 2. Convert to dex
"$ANDROID_HOME/build-tools/35.0.0/d8" \
  --min-api 28 --output dex classes/com/example/wap/nfc/*.class

# 3. Package the jar (contains classes.dex)
jar cf nfc-uid.jar -C dex classes.dex
```

---

# Usage / 运行方法 / 執行方法

Push the jar to the device and run it as root:

```bash
adb push nfc-uid.jar /data/local/tmp/
adb shell
```

Inside the device shell:

```sh
su

# Read the current controller UID
CLASSPATH=/data/local/tmp/nfc-uid.jar app_process /system/bin \
    com.example.wap.nfc.NfcUidCommand get

# Set a new UID (8 uppercase hex digits; convert lowercase to uppercase first)
CLASSPATH=/data/local/tmp/nfc-uid.jar app_process /system/bin \
    com.example.wap.nfc.NfcUidCommand set AABBCCDD
```

After a successful set, bring the reader near the device again — the new UID takes effect immediately, with no reboot or NFC toggle. Verify it with any NFC reader app or an access-control reader log.

Optional auto-rewrite daemon (`watch`):

```sh
mkdir -p /data/local/tmp/nfcuid
echo 1 > /data/local/tmp/nfcuid/enabled
echo AABBCCDD > /data/local/tmp/nfcuid/uid

CLASSPATH=/data/local/tmp/nfc-uid.jar app_process /system/bin \
    com.example.wap.nfc.NfcUidCommand watch /data/local/tmp/nfcuid
```

The daemon rewrites the UID automatically and prints `UID_RESTORED=...` whenever it differs from the `uid` file. Stop it by creating a `disable` file in the state directory or by deleting the directory.

---

# Troubleshooting / 故障排查 / 故障排查

| Symptom | Cause and fix |
| --- | --- |
| `NCI_ERROR=...SecurityException...` | Not running as root. Run after `su`; the process UID must be 0. |
| `NCI_ERROR=...ClassNotFoundException...` | The system AIDL method name/path differs on this version, or the jar is misplaced. Check `CLASSPATH` and the interface signature for the device's Android version. |
| `NCI response unavailable, status=...` | No NFCC response within 4 seconds. Make sure NFC is on (`getState` returns 3) and retry when the controller is not busy. |
| `CORE_SET_CONFIG rejected NFCID1` | The firmware rejected the value. Avoid reserved values (e.g. the `0x88` cascade tag, all-`00` on some firmware) and try an ordinary value. |
| `Controller UID readback mismatch` | The readback differs after writing; the firmware did not accept the value. Try another value. |
| `UID changed after discovery resumed` | The stack overwrote the UID when discovery restarted. Use the `watch` daemon, or the platform does not support a runtime-fixed UID. |
| Reader still sees the old value after `set` | The reader must reapply the RF field (pull away and approach again); the UID is only presented during anti-collision, and an existing connection does not change. |
| Daemon does not rewrite | Check that `enabled` contains `1`, `uid` is 8 uppercase hex digits, and NFC is ON. |

Use live logs to help diagnose:

```sh
logcat -s NfcService NfcNci NxpNfc
```

---

# References / 参考资料 / 參考資料

- Android HCE documentation: https://developer.android.google.cn/develop/connectivity/nfc/hce
- NXP AN13861 (`0x33` LA_NFCID1 and CORE_SET_CONFIG): https://www.nxp.com.cn/docs/en/application-note/AN13861.pdf
- AOSP `INfcAdapter.aidl`: https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/nfc/java/android/nfc/INfcAdapter.aidl
- AOSP `nci_packets.pdl`: https://android.googlesource.com/platform/system/nfc/+/refs/heads/main/src/nci_packets.pdl
- NFC Forum NCI specification: https://nfc-forum.org/build/specifications/controller-interface-nci-technical-specification/

---

# Disclaimer / 免责声明 / 免責聲明

## English

- This software is released for learning and research purposes only.
- You may only use it on devices and data that you own or are legally authorized to access.
- Please ensure that your use complies with all applicable local laws and regulations.
- The software is provided "AS IS", without any express or implied warranty. In no event shall the authors be liable for any claim, damage or other liability arising from the use of the software.
- All product names, trademarks and registered trademarks are the property of their respective owners and are used for identification purposes only.

## 简体中文

- 本软件仅用于学习与研究目的。
- 你只能在自己拥有或已获得合法授权的设备与数据上使用。
- 请确保你的使用符合当地法律法规。
- 本软件按「现状」提供，不附带任何明示或默示的担保；对于因使用本软件而产生的任何索赔、损害或其他责任，作者概不负责。
- 所有产品名称、商标及注册商标均归各自所有者所有，仅用于标识说明。

## 繁體中文

- 本軟體僅用於學習與研究目的。
- 你只能在自己擁有或已取得合法授權的裝置與資料上使用。
- 請確保你的使用符合當地法規。
- 本軟體按「現狀」提供，不附帶任何明示或默示的擔保；對於因使用本軟體而產生的任何索賠、損害或其他責任，作者概不負責。
- 所有產品名稱、商標及註冊商標均歸各自所有者所有，僅用於標示說明。

---

# License

Licensed under the MIT License. See the [LICENSE](LICENSE) file for the full text.

---

# Donate

**English:** If you would like to donate to me:

**简体中文：** 如果你想捐赠支持我：

**繁體中文：** 如果你想捐贈支持我：

- USDT (BEP20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- USDT (TRC20): `TCcHxQaE9As3a2nUBPYXXgue4HsPeHot8s`
- USDT (ERC20): `0xf411865df639a6c39ba628856c4b193a3f7779a0`
- HKD (FPS): Bank `930 EPAYLINKS TECHNOLOGY CO., LIMITED`; Account `ricklou2@outlook.com`
