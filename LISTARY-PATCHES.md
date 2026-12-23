# Listary 对 winit 0.30.13 的补丁

本分支 `listary/0.30.13` 从 `v0.30.13` 标签拉出，只放 Listary 需要的改动，由 Listary 仓库 `app/Cargo.toml` 的 `[patch.crates-io]` 以 git 源顶替 crates.io 的 winit 0.30.13。`v0.30.13` 的 `src/` 与 crates.io 发布包逐字相同（发布包里的 `Cargo.toml.orig` 就是仓库的 `Cargo.toml`），包版本没有改变。上游 [Apache-2.0](LICENSE) 许可证不变。

Slint 1.18 的 winit 后端、`accesskit_winit`、`glutin-winit` 都依赖 winit 0.30，顶替后它们用的是同一份。下文 `app/` 开头的路径都在 Listary 仓库。

## 改了什么

### 处理任务栏重建广播时先放锁（taskbar-created-deadlock）

[src/platform_impl/windows/event_loop.rs](src/platform_impl/windows/event_loop.rs) 的 `public_window_callback_inner` 里，`TASKBAR_CREATED` 分支原来拿着 `window_state_lock()` 调 `set_skip_taskbar`。现在先把 `skip_taskbar` 读出来、放掉锁，再调用。带 `LISTARY PATCH` 注释。

这是上游 [rust-windowing/winit#4563](https://github.com/rust-windowing/winit/pull/4563)（提交 `1fe178b2`，2026-07-27 合进 master）的回补，改法与上游相同。上游 0.30 线没有回补，crates.io 上 0.30 线最新仍是 0.30.13；0.31 已带这处修复，但 Slint 1.18 要求 0.30。

为什么要改：主屏缩放变化、插拔或切换主屏、Explorer 重启时，Windows 向所有顶层窗口广播 `TaskbarCreated`（[微软文档](https://learn.microsoft.com/en-us/windows/win32/shell/taskbar#taskbar-creation-notification)）。`set_skip_taskbar` 经 `ITaskbarList` 跨进程 `SendMessage` 给 Explorer，等待期间本线程会处理别人发来的同步消息。其中一条进到同一个窗口的 winit 回调、再拿同一把锁时，主线程就自己锁死了。Listary 在虚拟机里改缩放时撞上过一次，转储的主线程栈正是这条路径。

这处补丁只消掉这一条路径。winit 窗口过程里还有别处拿着锁调 Win32 接口（抓鼠标、光标裁剪、尺寸查询），没有发现第二处会跨进程等任务栏的，这里没有改动。

### 拖放目标应答 QueryInterface（drop-target-query-interface）

[src/platform_impl/windows/drop_handler.rs](src/platform_impl/windows/drop_handler.rs) 里拖放目标的 `QueryInterface` 原来是 `unimplemented!()`。现在问 `IUnknown` 或 `IDropTarget` 时把同一个指针加一次引用后交出去，返回 `S_OK`；问别的接口返回 `E_NOINTERFACE`；输出指针或接口 ID 为空时返回 `E_POINTER`。只要输出指针不为空，失败时先把它置空。带 `LISTARY PATCH` 注释。

为什么要改：winit 给每扇窗都用 `RegisterDragDrop` 注册这个拖放目标。系统本身不调它的 `QueryInterface`，但挂钩 OLE 的第三方模块（防泄密、文档加密软件）会调。这是 `extern "system"` 回调，panic 出不去，进程当场中止。Listary 7.1 在装了这类软件的机器上建第一扇窗就退出，Sentry 收到过多次。

上游在 0.31 重写拖放时修好了（[rust-windowing/winit#4571](https://github.com/rust-windowing/winit/pull/4571)），0.30 线没有回补，Slint 1.18 要求 0.30。

同一文件末尾的单元测试经虚表调 `QueryInterface`，跟第三方模块的调法一样：两种接口取到同一个指针、引用计数加减平衡、别的接口被拒且输出置空、空指针返回 `E_POINTER`。没有这处补丁，第一次调用就让测试进程中止。

### 一条唤醒消息跑完通道里所有用户事件（user-event-drain）

[src/platform_impl/windows/event_loop.rs](src/platform_impl/windows/event_loop.rs) 里 `run_on_demand` 和 `pump_events` 交给事件循环的那个回调，原来每收到一条用户事件的唤醒消息（`USER_EVENT_MSG_ID`），只从通道里取一个事件，取不到就 panic。现在收到一条就把此刻通道里的事件全取出来按顺序跑完；通道是空的就什么也不做。取法在 `take_pending_user_events`。带 `LISTARY PATCH` 注释。

为什么要改：`EventLoopProxy::send_event` 先把事件放进通道，再 `PostMessageW` 一条唤醒消息，不看 `PostMessageW` 成没成功。Windows 每个线程的投递队列有上限（默认 1 万条）。界面线程忙着的时候，一个后台线程投得多就会投满，之后的 `PostMessageW` 以 `ERROR_NOT_ENOUGH_QUOTA` 失败，事件却已经在通道里了。上游一条消息只取一个事件，于是之后每条唤醒消息跑的都是通道里最老的那个，新投的事件永远轮不到。Listary 展开 3 万个文件的文件夹时，图标线程一个图标投一次，就是这样：卡死时两个图标线程的最后错误码都是 1816，之后中键、托盘、热键的请求全压在通道末尾，菜单再也打不开。

改了以后，丢了的唤醒消息只是让它的事件等到下一条消息。跑这一批的过程中新投的事件有自己的唤醒消息，留到那时再跑，所以一个不停投事件的回调不会让这一批永远跑不完。前面的消息已经把事件取走了，后面那条消息看到的就是空通道，这不再是错误。

同一文件末尾的单元测试 `user_event_drain_tests` 往通道里直接放两个事件（相当于唤醒消息投失败），再正常投一个，泵一轮后三个都按顺序到；再补投一条空的唤醒消息，不 panic、什么也不跑。没有这处补丁，第一个断言只收到 `[1]`。

### dpi 从 crates.io 取（dpi-from-registry）

[Cargo.toml](Cargo.toml) 里 `dpi` 依赖去掉了 `path = "dpi"`，只留版本要求 `0.1.1`，带 `LISTARY PATCH` 注释。crates.io 发布包的清单本来就没有这个路径，所以这样解析出的依赖和用 crates.io 的 winit 0.30.13 时相同（现在是 dpi 0.1.2）。

不改的话，从 git 取 winit 会顺带用仓库里的 dpi 0.1.1，和别的包（如 muda）从 crates.io 取的 dpi 并存两份，两边的 dpi 类型对不上。只动了清单，没有动源码。

### 拿焦点时不补报 AltGr 带出的假左 Ctrl（altgr-fake-ctrl-on-focus）

[src/platform_impl/windows/keyboard.rs](src/platform_impl/windows/keyboard.rs) 的 `synthesize_kbd_state` 在窗口拿到或失去焦点时，把按着的修饰键补报成按键事件。现在当前布局有 AltGr、右 Alt 又按着时，不补报左 Ctrl（新函数 `is_alt_graph_fake_ctrl`）。带 `LISTARY PATCH` 注释。

为什么要改：德语、法语这类带 AltGr 的布局，按住 AltGr 时系统自己按下一个假的左 Ctrl。winit 平时按 `is_current_fake` 把这个假 Ctrl 的按下和抬起都丢掉，但拿焦点时读的是键盘状态，分不出真假，就补报了一个左 Ctrl 按下；用户松开 AltGr 时，假 Ctrl 的抬起又被丢掉。Slint 的修饰键只靠按键事件维护，于是一直当 Ctrl 按着：用 AltGr+键 的全局热键叫出 Listary 后，打的每个字都带 Ctrl，搜索框打不进字，`c` 还被当成 Ctrl+C。`is_current_fake` 靠「Ctrl 消息后面紧跟右 Alt 消息」认出假 Ctrl，拿焦点时没有后一条消息可看，所以按 `get_agnostic_mods` 的条件判断：布局有 AltGr 且右 Alt 按着。代价：真的同时按着左 Ctrl 和 AltGr 拿焦点时，补报会少一个 Ctrl；在用户重新按一次左 Ctrl 之前，即使先松开 AltGr、左 Ctrl 还按着，接收方也不当 Ctrl 按着；松开左 Ctrl 时收到一个没有按下的抬起，无害。

上游 master 的 `synthesize_kbd_state` 也是这样补报（2026-11 查过），没有修。

### 建窗选项：无标题栏和粗边框的工具窗（tool-window）

[src/platform/windows.rs](src/platform/windows.rs) 的 `WindowAttributesExtWindows` 加了 `with_tool_window(bool)`，默认关。打开时 [src/platform_impl/windows/window.rs](src/platform_impl/windows/window.rs) 建窗把新标志 `WindowFlags::TOOL_WINDOW` 置上，[src/platform_impl/windows/window_state.rs](src/platform_impl/windows/window_state.rs) 的 `to_window_styles` 见到它就去掉 `WS_CAPTION`、`WS_SIZEBOX`（即 `WS_THICKFRAME`）和 `WS_MAXIMIZEBOX`，加上 `WS_EX_TOOLWINDOW`、去掉 `WS_EX_APPWINDOW`。带 `LISTARY PATCH` 注释。

为什么要改：winit 给每扇顶层窗都留 `WS_CAPTION`（没有边框的窗也留，为了贴边吸附），而且每次显示、隐藏、改置顶都按自己记的标志整份重写样式，应用在建窗后补的 `WS_EX_TOOLWINDOW` 撑不到下一次重写。komorebi 这类平铺窗口管理器按「有标题栏、不是工具窗」认定要管的窗口，于是 Listary 的启动器被当成普通窗口：在第二个工作区叫不出来（被藏到别的工作区），第一次叫出时还被铺成半屏；预览弹窗也会被留一块平铺格。7.0 的启动器本来就是无标题栏的工具窗。另外，如果只去掉 `WS_CAPTION` 而留着 `WS_SIZEBOX`（`WS_THICKFRAME`），Windows 不再由 DWM 接管非客户区；窗口失焦收到 `WM_NCACTIVATE` 交给 `DefWindowProc` 时，user32 会直接在窗口外圈画一圈粗边框，导致 Listary 7.1.0.51 启动器关窗交还前台（或失焦瞬间）闪出白框（LIS-573）。启动器和预览弹窗只由程序改大小、不让用户拖边缩放，一并去掉 `WS_SIZEBOX | WS_MAXIMIZEBOX` 后系统不再画这圈边框，同时保住 LIS-481 对 komorebi 的行为。样式由 `to_window_styles` 一处算出，建窗和之后每次重写都走它，在这里加，winit 记的和窗口真实的样式始终是同一份。不开这个选项的窗口一位不变。

同一文件末尾的单元测试 `tool_window_tests` 核对：在带着 `RESIZABLE` 和 `MAXIMIZABLE` 的可见、置顶、弹出、隐藏四种标志组合下，打开 `TOOL_WINDOW` 时 `WS_CAPTION`、`WS_SIZEBOX`（`WS_THICKFRAME`）、`WS_MAXIMIZEBOX` 全清，且有 `WS_EX_TOOLWINDOW`、没有 `WS_EX_APPWINDOW`；不开时样式照旧。没有这处补丁，第一个测试编译不过（没有 `TOOL_WINDOW`）或断言失败。

## 升级或撤除时核对

1. 上游 0.30 线发了带 #4563 和拖放修复的版本，或 Slint 换到已带这两处修复的 winit（0.31 起）时，先按第 2 条核对 AltGr、用户事件、工具窗那三处（上游没有对应的修复记录，要看新版本的代码），都不用再补时，Listary 改回 registry 版本，删掉 `[patch.crates-io]` 里的 winit 一行。还要保留时，从新版本的标签拉新分支，把本分支的补丁提交搬过去。
2. 新版本里找 `TASKBAR_CREATED` 的分支，确认调 `set_skip_taskbar` 时不再持有 `window_state_lock()`；找拖放目标的 `QueryInterface`，确认不再是 `unimplemented!()`；找拿焦点时补报按键的地方（现在是 `synthesize_kbd_state`），确认右 Alt 按着时不补报 AltGr 的假左 Ctrl，没有就把这处补丁搬过去；找 `EventLoopProxy::send_event`，看投递失败时事件会不会留在通道里；看新版本有没有能让窗口建出来就是无标题栏和粗边框的工具窗、而且每次重写样式都保留的选项，没有就把工具窗这处补丁搬过去（Listary 的启动器和预览弹窗用它，见 `app/crates/listary-ui/src/backend.rs` 的 `window_birth_rider`）。
3. 在 `app/` 执行 `cargo tree -p listary --edges normal,build --locked -i winit` 和 `-i dpi`，确认 winit 和 dpi 各只有一份，winit 来源是本分支、dpi 来自 crates.io。`app/crates/listary-ui/tests/slint_discipline.rs` 也按锁文件检查 winit 的来源。
4. 拖放补丁在 Windows 上跑 `cargo test --lib drop_handler` 验证，AltGr 补丁跑 `cargo test --lib keyboard`（只测判断函数），用户事件补丁跑 `cargo test --lib user_event_drain`，工具窗补丁跑 `cargo test --lib tool_window`；新版本里找 `user event signaled but not received`，还在就说明一条消息仍只取一个事件。AltGr 的行为验证在虚拟机上做：加德语布局，把 Listary 热键设成 Ctrl+Alt+Ö，用 AltGr+Ö 叫出启动器后打 abc 要能进字。工具窗的行为验证在虚拟机上做：装 komorebi 默认配置、不加忽略规则，在第 1、2 个工作区各叫出启动器几次，要每次都在、第一次不被铺成半屏，预览弹窗也不被平铺；同时确认启动器失焦或关窗时不闪粗边框白框。任务栏补丁只改函数体，丢失后不会有编译错误。行为验证在虚拟机上做：开着欢迎窗口和文件搜索窗口，主屏缩放 100% 和 150% 来回改多次，再重启一次 Explorer，Listary 不应卡死。
